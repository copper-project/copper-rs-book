# Feedback loops and delayed delivery

<span class="version-marker" data-version="1.5">v1.5</span>
An estimator needs its previous estimate to compute its next one. A recorder may need that same estimate immediately. In the upcoming **Copper 1.5**, each connection can specify which iteration receives a task's output. The delivery policies in this chapter require 1.5 and are unavailable in 1.4.

## Run a loop with two feedback paths

Start at the root of a Copper 1.5 source checkout containing `examples/cu_future_feedback`, with the [Rust toolchain](./setup.md) installed. The example runs on your computer without robot hardware. Run it first with the serial scheduler, then with the eight-iteration pipeline:

```sh
cargo run -p cu-future-feedback
cargo run -p cu-future-feedback --features parallel-rt
```

Each command runs two missions. Both should finish with:

```text
Both feedback missions verified 1024 iterations.
```

In the `Nested` mission, follow one publication from task C. If C publishes on iteration 10, Observe reads it on iteration 10. A and B both read that same publication on iteration 14. The original time of validity travels with it. B also reads A's output from iteration 12. A task with two inputs can therefore see two different ages in one call to `process`.

![Nested mission with A to B delayed by two iterations, B to C by five, C to A and B by four, and C to Observe in the current iteration.](./images/nested-feedback.svg)

To open the same diagram locally, run this from the checkout root with `just` installed:

```sh
just graph examples/cu_future_feedback/copperconfig.ron nested.svg Nested
```

A violet hexagon gives the delay in iterations. An edge without a badge delivers in the current iteration. Follow the badges around a loop and add the numbers: A → B → C → A takes **11 iterations** (2 + 5 + 4), while B → C → B takes **9** (5 + 4). The loops share B → C and still have different return times.

## Choose what a consumer reads

Set `delivery` on the connection in the `cnx` list of your [task graph](./task-graph.md). For an output produced on iteration 10:

| Connection policy | Consumer receives that output on | When to use it |
| --- | --- | --- |
| `current` or `plus(0)` | Iteration 10 | A later task needs the fresh result. This is the default between distinct tasks. |
| `next` or `plus(1)` | Iteration 11 | The next update needs the preceding result. This is the default when a task connects directly to itself. |
| `plus(3)` | Iteration 13 | The algorithm requires exactly three iterations of delay. |
| `future` | Iteration 10 plus a positive offset chosen by the scheduler | The algorithm accepts a scheduler-selected delay. The offset is fixed for the compiled mission. |

For a running total, a one-task graph is enough. This entry belongs in `cnx` for a task named `total` with a `u64` output and input:

```ron
(src: "total", dst: "total", msg: "u64"),
```

On its first invocation, `total` receives an empty input and can use zero as its initial value. On its second invocation, it receives its first output. More generally, an input with delay D starts empty for D iterations. An empty payload that the producer publishes later also arrives at the configured offset.

The example's `Short` mission explicitly sets `delivery: future` on its self-loop. Its two supplied schedules both choose one iteration. The graph shows **`+n`** because the author gave the scheduler that choice. Use `next` when changing the delay would change the intended calculation.

## Break a cycle between tasks

Suppose Estimate feeds Control, and Control feeds Estimate. If both edges use `current`, each task needs a result the other has yet to produce. Copper reports the cycle at compile time and prints the alternative RON edits. Choose the edge according to which task needs fresh data.

For example, use these two entries in `cnx` when Control needs the **current estimate** and Estimate needs the **previous command**:

```ron
(src: "estimate", dst: "control", msg: "State"),
(src: "control", dst: "estimate", msg: "Command", delivery: next),
```

On iteration 10, Estimate reads command 9, produces state 10, and Control uses state 10. Moving the delay onto Estimate → Control would make Control read state 9 instead. The same rule applies to longer and overlapping loops: every directed cycle needs at least one delayed edge.

For larger delays or deeper pipelines, Copper checks that the configured CopperList count can hold the in-flight iterations and reserved deliveries. If the planner reports insufficient storage, use its required count when setting `logging.copperlist_count` for that schedule. Use `just graph` to inspect delivery policies and [ConsoleMon](./monitoring.md) to follow the running tasks in the DAG and HOP views.
