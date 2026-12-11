# Feedback loops and delayed delivery

<span class="version-marker" data-version="1.5">v1.5</span>
A mobile robot's motion planner runs repeatedly as the robot moves. One way to plan efficiently is to keep the untraveled part of the previous trajectory and use it as the starting guess for the next one. On each update the planner needs two things: **the pose we just estimated** and **the trajectory we produced last time**. Meanwhile, the controller needs the trajectory the planner produces *this* time.

Draw those tasks on paper and the planner has an arrow back to itself. The robot's task graph can contain cycles. Only the connections that must deliver **within one iteration** have to form a directed acyclic graph (DAG). Let's wire the planner and see where that distinction matters.

## Feed the previous trajectory back to the planner

Suppose your [task graph](./task-graph.md) already has tasks named `localize`, `plan`, and `control`, with `Pose` and `Trajectory` as their message types. In `copperconfig.ron`, the relevant entries in `cnx` are:

```ron
(src: "localize", dst: "plan",    msg: "Pose"),
(src: "plan",     dst: "plan",    msg: "Trajectory"),
(src: "plan",     dst: "control", msg: "Trajectory"),
```

The middle line is the feedback connection. **A direct task self-loop defaults to `next`.** The two connections between distinct tasks default to `current`. The planner publishes one trajectory, and Copper delivers it to two readers at different times.

| Iteration | Pose available to Plan | Trajectory available to Plan | Trajectory available to Control |
| --- | --- | --- | --- |
| 0 | Pose 0 | Empty | Plan 0 |
| 1 | Pose 1 | Plan 0 | Plan 1 |
| 2 | Pose 2 | Plan 1 | Plan 2 |

In the planner's `CuTask` implementation, declare the inputs in connection order with `input_msg!('m, Pose, Trajectory)`. Inside `process`, `input.0.payload()` gives you the pose and `input.1.payload()` gives you the previous trajectory. Handle `None` on the trajectory input by planning from the current pose and goal. With `Some(previous)`, trim the part the robot has traveled and refine the remainder using the new pose. Publish the result with `output.set_payload(trajectory)`. On iteration 1, Control can already act on Plan 1 while the planner's input still refers to Plan 0.

## Choose the delayed edge when a loop spans tasks

Now suppose you move trajectory smoothing into its own task. You want the controller to use the smoothed trajectory, and you want the next planning pass to start from the trajectory actually sent to the controller. Keep `localize → plan` and replace the two other connections above with these three:

```ron
(src: "plan",   dst: "smooth",  msg: "Trajectory"),
(src: "smooth", dst: "control", msg: "Trajectory"),
(src: "smooth", dst: "plan",    msg: "Trajectory", delivery: next),
```

Walk through iteration 10. Plan starts from the smoothed trajectory from iteration 9 and produces a new candidate. Smooth refines that candidate, and Control receives the result on iteration 10. **Moving `next` to the other edge would change the robot's behavior**. Smooth would work on candidate 9, so Control would receive a trajectory based on the previous pose.

If you omit `delivery` on both edges between Plan and Smooth, each task needs the other's output before it can run. Copper reports `plan -> smooth -> plan` at compile time and prints the RON alternatives for delaying an edge. Choose the edge according to which result may be older. For longer or overlapping loops, the same test applies: if you follow only current-iteration edges, you must never get back to the task where you started.

## Decide how old an input may be

Delivery is measured in **CopperList iterations**. For a trajectory published on iteration 10:

| Policy on the connection | When the reader receives it |
| --- | --- |
| `current` or `plus(0)` | Iteration 10 |
| `next` or `plus(1)` | Iteration 11 |
| `plus(3)` | Iteration 13 |
| `future` | Iteration 10 + a positive offset selected by the scheduler |

Use an exact delay when the algorithm depends on a particular input age. A planner that assumes the immediately preceding trajectory should ask for `next`. Use `future` when the consumer can work with whichever positive offset the scheduler chooses. That choice is fixed for the compiled mission, so the input age does not vary from one invocation to the next.

A connection with delay D starts with D empty inputs. After startup, an empty payload published by the producer also arrives D iterations later. A delivered message keeps its original time of validity. For example, a pose measured at time *t* still describes the robot at *t* when the planner reads it three iterations later.

## Trace two loops that share an edge

From the root of a Copper source checkout with the [Rust toolchain](./setup.md) and `just` installed, render the `Nested` mission in the feedback example:

```sh
just graph examples/cu_future_feedback/copperconfig.ron nested.svg Nested
```

![Nested mission with A to B delayed by two iterations, B to C by five, C to A and B by four, and C to Observe in the current iteration.](./images/nested-feedback.svg)

Start at **C**. Observe sees C's output on the same iteration. The violet **+4** on each of the other two edges means A and B receive that same output four iterations later. At iteration 14, B therefore sees C's output from iteration 10 alongside A's output from iteration 12.

Now trace a complete loop. A → B → C → A spans **11 iterations** (2 + 5 + 4). B → C → B shares the middle edge and spans **9 iterations** (5 + 4). The numbers add around the path even though Copper only needs to reserve storage for the individual deliveries. If the planner reports insufficient CopperLists, use its required count for `logging.copperlist_count`. The count also depends on how many iterations the schedule keeps in flight.

Run the example to check the ages and producer identities, first in serial and then with the eight-iteration pipeline:

```sh
cargo run -p cu-future-feedback
cargo run -p cu-future-feedback --features parallel-rt
```

Each command finishes with `Both feedback missions verified 1024 iterations.` The second mission, `Short`, uses `future` on a self-loop. Its graph badge reads **+n** because the offset is scheduler-selected. Both supplied schedules choose one iteration. For live task status while an application runs, see [ConsoleMon](./monitoring.md).
