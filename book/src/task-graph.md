# The Task Graph: copperconfig.ron

The file `copperconfig.ron` is the heart of your robot's architecture. It defines **what
tasks exist**, **how they connect**, and **what parameters they receive**. Copper reads
this file at compile time to generate a deterministic scheduler.

The format is [RON](https://github.com/ron-rs/ron) (Rusty Object Notation) -- a
human-readable data format designed for Rust.

## The complete example

Here is the `copperconfig.ron` from our template project:

```ron
(
    tasks: [
        (
            id: "src",
            type: "tasks::MySource",
        ),
        (
            id: "t-0",
            type: "tasks::MyTask",
        ),
        (
            id: "sink",
            type: "tasks::MySink",
        ),
    ],
    cnx: [
        (
            src: "src",
            dst: "t-0",
            msg: "crate::tasks::MyPayload",
        ),
        (
            src: "t-0",
            dst: "sink",
            msg: "crate::tasks::MyPayload",
        ),
    ],
)
```

This defines a three-task pipeline:

```text
MySource  ──▶  MyTask  ──▶  MySink
  "src"        "t-0"        "sink"
```

We will discuss these 3 traits (Source, Task, Sink) later.  
For the moment, let's focus on the content of the file.


## The `tasks` section

Each entry in the `tasks` array declares one task:

```ron
(
    id: "src",                    // Unique string identifier
    type: "tasks::MySource",      // Rust type that implements the task
    kind: source,                 // Optional but recommended: source | task | sink
),
```

- **`id`** -- A unique name for this task instance. Used to reference it in connections.
- **`type`** -- The fully qualified path to the Rust struct (relative to your crate root).
- **`kind`** -- <span class="version-marker" data-version="1.0">v1.0</span>
  Declares whether the Rust type implements `CuSrcTask`, `CuTask`, or
  `CuSinkTask`. Use `source`, `task`, or `sink`.
  Copper can still infer the ordinary roles for legacy
  configs when the graph shape is unambiguous, but explicit `kind` is the preferred form.

  <span class="version-marker" data-version="1.3">v1.3</span>
  For a transform implementing `CuStatelessTask`, use `kind: stateless_task`; see the
  [working transform example](./advanced-tasks.md#a-transform-that-can-process-independent-cycles).

### Optional task fields

Beyond `id` and `type`, each task entry supports several optional fields:

- **`config`** -- A key-value map of parameters passed to the task's `new()` constructor
  as an `Option<&ComponentConfig>`. We'll see how to read them in the
  [Task Anatomy](./task-anatomy.md) chapter.

  ```ron
  (
      id: "gpio",
      type: "cu_rp_gpio::RPGpio",
      config: {
          "pin": 4,
      },
  ),
  ```

- **`missions`** -- A list of mission IDs in which this task is active. Copper supports
  defining multiple "missions" (configurations of the same robot for different scenarios).
  A task only gets instantiated if the current mission is in its list. If omitted, the task
  is active in all missions.

  ```ron
  (
      id: "lidar",
      type: "tasks::LidarDriver",
      missions: ["outdoor", "mapping"],
  ),
  ```

- **`background`** -- When set to `true`, a compatible task runs on a
  **background thread** instead of the critical path. Useful for stages that do heavy or
  blocking work (network I/O, disk writes) that shouldn't affect the deterministic
  scheduling of other tasks.

  ```ron
  (
      id: "telemetry",
      type: "tasks::TelemetryUploader",
      background: true,
  ),
  ```

  <span class="version-marker" data-version="1.0">v1.0</span>
  Sources can also run in the background. To run a source or task on a specific
  thread pool instead of the default `background` one, use the
  object form `background: (pool: "name")`. See
  [Thread Pools, Affinity, and Real-Time Scheduling](./thread-pools.md) for declaring pools
  with custom sizing, CPU affinity, and real-time priority.

- **`background_process_empty`** --
  <span class="version-marker" data-version="1.1" title="Minimum patch on the 1.1 release line">v1.1.4</span>
  <span class="version-marker" data-version="1.2" title="Minimum patch on the 1.2 release line; also available in newer releases">v1.2.2</span>
  On a regular background task, set this to
  `true` to dispatch jobs even when inputs are empty. The default is `false`;
  completed results are still collected on empty ticks. See
  [background pool behavior](./thread-pools.md#background) for an example.

- **`logging`** -- Controls whether Copper's unified logger records the output messages of
  this task. Set `enabled: false` to reduce log size for high-frequency or uninteresting
  tasks.

  ```ron
  (
      id: "fast-sensor",
      type: "tasks::HighRateSensor",
      logging: (enabled: false),
  ),
  ```

## The `cnx` (connections) section

Each entry in `cnx` wires one task's output to another's input:

```ron
(
    src: "src",                          // Producing task's id
    dst: "t-0",                          // Consuming task's id
    msg: "crate::tasks::MyPayload",      // Rust type of the message payload
),
```

- **`src`** -- The `id` of the task producing the message.
- **`dst`** -- The `id` of the task consuming the message.
- **`msg`** -- The fully qualified Rust type of the payload (see next chapter for a focus on this).
- **`missions`** (optional) -- A list of mission IDs in which this connection is active,
  just like the `missions` field on tasks. If omitted, the connection is active in all
  missions.

  ```ron
  (
      src: "lidar",
      dst: "mapper",
      msg: "crate::tasks::PointCloud",
      missions: ["outdoor", "mapping"],
  ),
  ```

If a source or regular task intentionally exposes an output that is unused in a given
graph, point that connection at `dst: "__nc__"`. This keeps the output message type
explicit without adding a dummy sink.

<span class="version-marker" data-version="1.5">v1.5</span>
A connection can also specify which iteration receives its message. See [Feedback Loops and Delayed Delivery](./feedback-loops.md) for self-loops and multi-task feedback.

## Compile-time constants

<span class="version-marker" data-version="1.1">v1.1</span>
Robot geometry and other values that define the compiled application can live in the
top-level `constants` array. Numeric constants can select a Rust storage type or an SI
quantity and unit:

```ron
constants: [
    (id: "MAX_DETECTIONS", storage: usize, value: 64),
    (
        id: "CAMERA_TRANSLATION",
        module: "frames::camera",
        quantity: length,
        value: [0.18, 0.0, 0.31],
    ),
]
```

This generates `constants::MAX_DETECTIONS` and
`frames::camera::CAMERA_TRANSLATION`. Values with a physical quantity are normalized to
the coherent SI unit during compilation.

For a struct with a const constructor, provide an explicit Rust `type` and `expression`
instead of `value`:

```ron
(
    id: "WORLD_TO_ROBOT",
    module: "transforms",
    type: "cu_transform::TypedTransform3D<f32, cu_transform::WorldFrame, cu_transform::RobotFrame>",
    expression: "cu_transform::TypedTransform3D::<f32, cu_transform::WorldFrame, cu_transform::RobotFrame>::from_translation_euler_xyz(crate::frames::robot::TRANSLATION, crate::frames::robot::ROTATION)",
)
```

Expressions may reference other generated constants and compose values through const
methods. Rust checks the declared type and rejects non-const operations. Use fully qualified
dependency paths and `crate::...` paths because the expression is compiled in its generated
module. See `examples/cu_config_constants` for typed transforms and include merging.

### How this compares to ROS

In ROS 2, you'd create publishers and subscribers on named topics, and they'd find each
other at runtime via DDS discovery. In Copper, connections are **explicit and resolved at
compile time**. If you reference a task `id` that doesn't exist, you get a compile error --
not a silent runtime misconfiguration.

## There's more

The configuration file we've seen here is minimal on purpose. Real-world Copper projects
can use additional top-level sections for monitoring, logging tuning, rate limiting,
missions, and modular composition. We'll cover these throughout the book as we go.
