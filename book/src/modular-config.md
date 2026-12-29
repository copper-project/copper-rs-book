# Modular Configuration

In the previous chapter we saw how a workspace separates **code** into multiple crates.
But what about the configuration? As your robot grows, a single `copperconfig.ron` with
dozens of tasks and connections becomes hard to read and maintain. What if you have two
motors that use the same driver with different parameters? You'd have to duplicate the
task entry and hope you keep them in sync.

Copper solves this with **modular configuration**: the ability to split your RON file into
smaller pieces and compose them with parameter substitution.

## The `includes` section

The key feature is the `includes` array at the top level of `copperconfig.ron`. Each entry
specifies a path to another RON file and an optional set of parameters:

```ron
(
    tasks: [],
    cnx: [],
    includes: [
        (
            path: "sensor.ron",
            params: { "id": "front", "pin": 4 },
        ),
    ],
)
```

When Copper processes this configuration, it reads `sensor.ron`, substitutes the
parameters, and merges the resulting tasks and connections into the main configuration.

## Selecting graph fragments with Cargo features

<span class="version-marker" data-version="1.1">v1.1</span>
Use `when` on an include when a Cargo feature also enables an optional component crate:

```ron
includes: [
    (path: "graph/base.ron"),
    (
        path: "graph/jetson_mipi.ron",
        when: Feature("jetson-mipi"),
    ),
]
```

The complete included fragment is removed when the feature is off. Copper skips the file
before reading, validation, and code generation, so task types and message types from an
unavailable target crate never become Rust references.

The available predicates compose without putting conditions on individual graph elements:

```ron
when: Not(Feature("camera"))
when: All([Feature("camera"), Feature("recording")])
when: Any([Feature("mipi"), Feature("usb-camera")])
```

Forward the consuming crate's active features from its build script:

```toml
[features]
default = []
jetson-mipi = ["dep:cu-gstreamer"]

[build-dependencies]
cu29-build = "1.1"
```

```rust
// build.rs
fn main() {
    cu29_build::setup();
}
```

The optional dependency may also live in a target-specific dependency table. See
`examples/cu_feature_gated_camera` for the complete Linux/aarch64 camera example.

## Parameter substitution with `{{param}}`

Inside an included file, parameters are referenced using double curly braces:

```ron
// sensor.ron
(
    tasks: [
        (
            id: "sensor_{{id}}",
            type: "tasks::SensorDriver",
            config: { "pin": {{pin}} },
        ),
    ],
    cnx: [],
)
```

When included with `params: { "id": "front", "pin": 4 }`, this expands to:

```ron
(
    tasks: [
        (
            id: "sensor_front",
            type: "tasks::SensorDriver",
            config: { "pin": 4 },
        ),
    ],
    cnx: [],
)
```

The `{{id}}` becomes `front` and `{{pin}}` becomes `4`. Simple text substitution --
it works in task IDs, config values, message types, or anywhere else in the RON file.

## Reusing the same file with different parameters

The real power shows up when you include the **same file multiple times** with different
parameters. This is the robotics equivalent of "instantiate the same component twice with
different settings."

Consider a robot with two motors -- left and right. They use the same driver code, but
different GPIO pins:

```ron
// motors.ron
(
    tasks: [
        (
            id: "motor_{{id}}",
            type: "tasks::MotorDriver",
            config: { "pin": {{pin}}, "direction": "{{direction}}" },
        ),
    ],
    cnx: [],
)
```

In your main configuration, include it twice:

```ron
(
    tasks: [],
    cnx: [],
    includes: [
        (
            path: "motors.ron",
            params: { "id": "left",  "pin": 4, "direction": "forward" },
        ),
        (
            path: "motors.ron",
            params: { "id": "right", "pin": 5, "direction": "reverse" },
        ),
    ],
)
```

This produces two tasks: `motor_left` on pin 4 and `motor_right` on pin 5. One file
defines the motor pattern; the main config just says "give me two of them with these
settings."

## A complete example

Here's a more realistic configuration that combines local tasks, included subsystems,
monitoring, and logging:

```ron
(
    tasks: [
        (
            id: "planner",
            type: "tasks::PathPlanner",
        ),
    ],
    cnx: [
        (
            src: "sensor_front",
            dst: "planner",
            msg: "crate::messages::SensorData",
        ),
        (
            src: "sensor_rear",
            dst: "planner",
            msg: "crate::messages::SensorData",
        ),
        (
            src: "planner",
            dst: "motor_left",
            msg: "crate::messages::MotorCommand",
        ),
        (
            src: "planner",
            dst: "motor_right",
            msg: "crate::messages::MotorCommand",
        ),
    ],
    monitor: ( type: "cu_consolemon::CuConsoleMon" ),
    logging: (
        slab_size_mib: 1024,
        section_size_mib: 100,
    ),
    includes: [
        (
            path: "sensor.ron",
            params: { "id": "front", "pin": 2 },
        ),
        (
            path: "sensor.ron",
            params: { "id": "rear", "pin": 3 },
        ),
        (
            path: "motors.ron",
            params: { "id": "left",  "pin": 4, "direction": "forward" },
        ),
        (
            path: "motors.ron",
            params: { "id": "right", "pin": 5, "direction": "reverse" },
        ),
    ],
)
```

The main config file focuses on **architecture** -- how subsystems connect to each other.
The included files focus on **component definition** -- what a sensor or motor looks like.
The connections in the main file reference tasks by their expanded IDs (`sensor_front`,
`motor_left`), which are predictable from the template + parameters.

## Recursive includes

Included files can themselves include other files. This lets you build hierarchical
configurations:

```text
copperconfig.ron
├── includes left_arm.ron
│   ├── includes shoulder_motor.ron
│   └── includes elbow_motor.ron
└── includes right_arm.ron
    ├── includes shoulder_motor.ron
    └── includes elbow_motor.ron
```

Each level can pass different parameters down, so `shoulder_motor.ron` is written once but
instantiated four times (left shoulder, left elbow, right shoulder, right elbow) -- each
with its own pin assignments and IDs.

## Where to put included files

There's no strict rule, but a common convention in workspace projects is to keep included
RON files next to the main `copperconfig.ron`:

```text
apps/cu_example_app/
├── copperconfig.ron        # Main config (includes the others)
├── sensor.ron              # Sensor subsystem template
├── motors.ron              # Motor subsystem template
└── src/
    └── ...
```

For very large projects, you might create a `config/` subdirectory and use relative paths
in the includes:

```ron
includes: [
    ( path: "config/sensor.ron", params: { ... } ),
]
```

## Identifying robots in a fleet

<span class="version-marker" data-version="1.5">v1.5</span>
Can drone 17 and ground robot 17 share a network? Yes. Copper identifies a
robot within a deployment by the pair `(subsystem_code, instance_id)`. Each
subsystem has its own range of instance IDs.

Suppose you already have a graph for each kind of robot in
`drone.ron` and `ground.ron`. Set the `subsystems` field in the shared
`multi_copper.ron` file to declare 200 drones and 100 ground robots.

```ron
subsystems: [
    (id: "ground", config: "ground.ron", instances: 100),
    (id: "drone", config: "drone.ron", instances: 200),
],
```

The `instances` field is a count. It defaults to one, and IDs start at zero.
Copper sorts subsystem names alphabetically and numbers them from zero, so
`drone` gets code `0` even though it appears second.

| Subsystem | Subsystem code | Instance IDs | Identity of robot 17 |
|---|---|---|---|
| `drone` | 0 | 0–199 | `(0, 17)` |
| `ground` | 1 | 0–99 | `(1, 17)` |

### Assign an ID at startup

The manifest declares the fleet. Your launcher chooses which instance each
runtime represents. For drone 17, add `.with_instance_id(17)` to the drone
app's builder before `.build()`. Give every drone a different ID. If you
omit this call, the builder defaults to `0`, so two drones using the default
would have the same identity.

Inside a [task callback](task-anatomy.md), read
`(ctx.subsystem_code(), ctx.instance_id())`. On drone 17 you should see
`(0, 17)`. On ground robot 17 the same expression gives `(1, 17)`.

### Identify the sender of a message

The task context identifies the local robot. When a received message carries
a `CuMsgOrigin` in `msg.metadata.origin`, use both `origin.subsystem_code`
and `origin.instance_id` to identify the sender. Checking only the instance
ID would group both robots' messages together.

Build all participants from the same subsystem list. Reordering the entries
preserves the codes, but adding `base` would shift `drone` to code `1` and
`ground` to code `2`. Use the generated app's `subsystem().code()` accessor
instead of hard-coding the numbers in the table.

### Share a bus across the fleet

Drone 42 wants to ask every drone for a status update. Later it wants to
ask just drone 17. Use one **bus** for both requests. The bus names the
channels that can exchange a message type. Each receiver decides whether
to act on a particular request.

Start with the fleet above and a working [bridge](bridges.md)
called `link` in `drone.ron`. Assume your app already has a `sender` task,
a `listener` sink and a `demo::StatusRequest` payload with one field,
`target_id: Option<u32>`. Only drones subscribe, so an instance ID is
enough to select a destination.

Configure the bridge's `Tx(id: "ask")` and `Rx(id: "requests")` channels
to use the same transport topic on every drone. Add these entries to
`cnx` in `drone.ron`.

```ron
(src: "sender", dst: "link/ask", msg: "demo::StatusRequest"),
(src: "link/requests", dst: "listener", msg: "demo::StatusRequest"),
```

Add this field alongside `subsystems` in `multi_copper.ron`.

```ron
buses: [
    (
        id: "status",
        publishers: ["drone/link/ask"],
        subscribers: ["drone/link/requests"],
        msg: "demo::StatusRequest",
    ),
],
```

Each path reads `subsystem/bridge/channel`. One entry covers all 200
instances. Copper checks channel direction, local wiring, message types
and bridge compatibility. Your bridge handles delivery. Naming the bus
`status` does not configure a network topic or guarantee delivery.

### Is this request for me?

In the sender's `process` callback, choose one of these calls per request.

```rust,ignore
output.set_payload(demo::StatusRequest { target_id: None });     // All drones
output.set_payload(demo::StatusRequest { target_id: Some(17) }); // Drone 17
```

In the listener's `process` callback, compare the target with the local
robot's identity (the **ego** perspective). Put this before handling the
request.

```rust,ignore
let Some(request) = input.payload() else {
    return Ok(());
};
if let Some(target) = request.target_id
    && target != ctx.instance_id()
{
    return Ok(());
}
```

Every drone that receives the broadcast passes this check. For
`Some(17)`, drone 18 can still receive the message but skips the work.
If several subsystems subscribe, put the full destination pair in the
payload and compare it with `(ctx.subsystem_code(), ctx.instance_id())`.

### Who sent it?

To accept requests only from drone 42, add this **provenance** check
after the target check. Use a bridge that preserves sender metadata,
such as the Copper Zenoh bridge with a Copper sender.

```rust,ignore
let Some(origin) = input.metadata.origin.as_ref() else {
    return Ok(());
};
if origin.subsystem_code != ctx.subsystem_code() || origin.instance_id != 42 {
    return Ok(());
}
println!("Drone {} accepted a request from drone 42", ctx.instance_id());
```

Here the sender must be a drone like the receiver. Ground robot 42 has
the same instance ID but a different subsystem code. Missing provenance
also causes the listener to skip the request.

Try both requests from drone 42 with listeners on drones 17 and 18.
For the broadcast, look for a line on both listeners. For the targeted
request, only drone 17 should print. Repeat from drone 41 and both
listeners should stay quiet.

### Select senders and receivers with Zenoh routes

Want drone 18 to skip requests for drone 17 before they reach its task?
Give each drone its own subscription on the Zenoh bridge.
Keep the bus and `cnx` entries above. In `drone.ron`, replace the two
entries in the `link` bridge's `channels` list with these.

```ron
Tx(id: "ask", route: "fleet/drone/requests/17"),
Rx(id: "requests", route: "fleet/drone/requests/{instance_id}"),
```

At bridge startup, Zenoh routes expand `{instance_id}` to the **local**
Copper instance ID on both Tx and Rx. Drone 17 subscribes to
`fleet/drone/requests/17` and drone 18 subscribes to
`fleet/drone/requests/18`. Every sender using this configuration publishes
to drone 17. Try sending `target_id: None` from drone 42. Only drone 17's
subscription matches, even though the payload allows any receiver.

To select by sender instead, put the local ID in the Tx route. Choose
one row for the two `route` values and restart the apps.

| Who should receive requests? | Tx on the sender | Rx on the listener |
|---|---|---|
| All drones on a shared topic | `fleet/drone/requests` | `fleet/drone/requests` |
| All drones, with a topic per sender | `fleet/drone/from/{instance_id}` | `fleet/drone/from/*` |
| All drones listening only to drone 42 | `fleet/drone/from/{instance_id}` | `fleet/drone/from/42` |
| Only drone 17, from any sender | `fleet/drone/requests/17` | `fleet/drone/requests/{instance_id}` |

The wildcard matches one path segment. Keep `drone` in the path so
ground robot 42 can use a separate namespace. To change destinations
on each request, use the shared topic and the target check above.
You can still check provenance on any route. Configure peer connectivity
separately in the Zenoh session.

## Instance-specific overrides for swarms

When several robots share the same subsystem code but need different calibration data, keep
the base subsystem graph static and use a multi-Copper umbrella file with a conventional
instance override tree:

```ron
(
    subsystems: [
        (id: "robot", config: "robot_base.ron"),
    ],
    interconnects: [],
    instance_overrides_root: "instances",
)
```

Copper will then probe:

```text
instances/<instance_id>/<subsystem_id>.ron
```

So instance `17` for subsystem `robot` resolves:

```text
instances/17/robot.ron
```

That file applies only config overlays, not topology changes:

```ron
(
    set: [
        (
            path: "tasks/imu/config",
            value: {
                "gyro_bias": [0.012, -0.004, 0.008],
            },
        ),
    ],
)
```

Supported paths are intentionally small:

- `tasks/<id>/config`
- `resources/<id>/config`
- `bridges/<id>/config`

This keeps the graph static while letting each robot carry its own calibration or hardware
parameters in git. See `examples/cu_instance_overrides_demo/` for a minimal example.

## Difference with ROS

In ROS 2, configuration reuse is handled through **launch file composition** and
**YAML parameter files**. You can include other launch files and remap parameters:

```python
# ROS 2: composing launch files
IncludeLaunchDescription(
    PythonLaunchDescriptionSource('motor_launch.py'),
    launch_arguments={'motor_id': 'left', 'pin': '4'}.items(),
)
```

Copper's approach is similar in spirit but different in execution:

| | ROS 2 | Copper |
|---|---|---|
| **Format** | Python launch files + YAML | RON files with `{{param}}` substitution |
| **Reuse** | `IncludeLaunchDescription` | `includes` array in RON |
| **Parameters** | Launch arguments + YAML files | `params` map with text substitution |
| **Validation** | Runtime | Compile time |
| **Nesting** | Launch files can include other launch files | RON files can include other RON files |

The main advantage of Copper's approach is simplicity: parameterization remains text
substitution, while the only conditional composition is a small typed predicate on whole
includes. There is no Python logic or per-task `if/else` chain. The result is a flat list
of tasks and connections that Copper validates at compile time.

## Further reading

- [Modular Configuration](https://copper-project.github.io/copper-rs/Modular-Configuration/)
  in the official Copper documentation.
- [Configuration reference](https://copper-project.github.io/copper-rs/Copper-Configuration-file-Reference/)
  for the full RON schema.
- `examples/modular_config_example/` in the
  [copper-rs repository](https://github.com/copper-project/copper-rs) for a working
  example.
