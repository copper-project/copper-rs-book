# Keeping state across a mission switch

<span class="version-marker" data-version="1.5">v1.5</span>
Imagine previewing a camera feed and then switching to recording. The
preview ends on frame 3. You want the recording to begin on frame 4 so
you can line up the footage with the rest of the run.

Normally the [mission runner](./app-lifecycle.md) releases the first graph
before building the second. Even a task with the same ID starts fresh.
With **migration**, you choose which tasks pass state directly to the next
[mission](./missions.md).

> **The robot can keep moving while the control loop pauses.** The call to
> `transition_to` runs synchronously. Even a driver that stays connected
> sends no new commands through the graph during the switch. Decide what
> the actuators should do during the gap and if the next mission never starts.

## Try it with a frame counter

From the root of the `copper-rs` checkout, run this example with Cargo
and the default features. It generates frame numbers on your development
machine and needs no camera.

```sh
cargo run -p cu-missions --example migration
```

Look for these lines.

```text
Preview
  frame 1
  frame 2
  frame 3
Record
  frame 4
  frame 5
  frame 6
Preview again
  frame 1
  frame 2
  frame 3
```

Why does the counter keep going on the first switch and reset on the
second? Open `examples/cu_missions/examples/migration.ron`. Both missions
use the same `FrameCounter` source. Only one direction has a transition.

```ron
transitions: [
    (from: "preview", to: "record", migrate: [
        // Call Freezable::migrate on the old counter with the new counter.
        // Skip the old counter's stop and the new counter's start.
        "counter",
    ]),
],
```

In the adjacent `migration.rs`, the application calls
`runner.transition_to(AppMission::Record)?;`. Copper constructs the new
counter with `frame` set to zero. Then it calls this method in
`impl Freezable for FrameCounter`.

```rust,ignore
fn migrate(&mut self, next: &mut Self) -> CuResult<()> {
    next.frame = self.frame;
    Ok(())
}
```

Here `self` is the preview counter and `next` is the recording counter.
The new counter now holds 3. Its first `process` increments that to 4.
On the way back, Copper finds no reverse entry, so the fresh preview
counter increments from zero to 1.

Try adding this second entry inside `transitions` and rerun the command.

```ron
(from: "record", to: "preview", migrate: ["counter"]),
```

The final preview should now begin on **frame 7**. In your own app, add
`transitions` beside `missions` in `copperconfig.ron` and implement
`migrate` for each selected component. The default implementation returns
an error. The separate `freeze` and `thaw` methods handle replay.

## Decide whether to run stop and start

The short form is **continuous**. Copper skips the outgoing task's `stop`
and the incoming task's `start`. This lets a driver keep an open connection.
For a connection stored in an `Option`, you can move ownership with
`next.connection = self.connection.take();`. Check that it exists and suits
the new configuration before taking it. The old task must be safe to drop
and the new task ready to process immediately.

Sometimes the old task needs to finish work and the new one needs to
initialize with the transferred value. Replace `"counter"` in the list
with this entry to run both hooks.

```ron
// Stop the preview counter, call Freezable::migrate, then start the recording counter.
(id: "counter", continuous: false),
```

The example has empty start and stop hooks, so the numbers stay the same.
For a real driver, make sure `stop` leaves the state available and `start`
preserves it. If only the IDs differ, use
`(from: "preview_counter", to: "record_counter")` for the same Rust type.

## Advanced transfer between different task types

A survey builds a track one observation at a time. Racing needs a finished
map. You can connect these tasks even when their types, IDs and roles
differ. In this example, `with` names a Rust function you write.

```ron
transitions: [
    (from: "survey", to: "race", migrate: [
        // After track.stop() and before map.start(), Copper calls
        // crate::finish_survey(&mut survey.track, &mut race.map).
        (from: "track", to: "map", with: "crate::finish_survey"),
    ]),
],
```

For example, if both tasks store the same kind of point in a vector,
the function at the application crate root could move the surveyed points.

```rust,ignore
fn finish_survey(old: &mut TrackBuilder, next: &mut RaceMap) -> CuResult<()> {
    if old.points.is_empty() {
        return Err("cannot race without a track".into());
    }
    next.points = core::mem::take(&mut old.points);
    Ok(())
}
```

Rust checks both argument types. This function replaces the call to
`Freezable::migrate` and always runs between stop and start. Both tasks
must have live instances. Background and stateless tasks cannot migrate.

## Plan for the time between commands

- Choose a switch point where the robot can tolerate a pause. Request and
  drain pending work first. Measure the gap from the last old command to
  the first new one under load, including construction and device readiness.
  Keep expensive map processing out of the handoff.
- Both graphs briefly occupy memory. Open exclusive devices in `start`.
  A resource factory that opens the same device during construction can
  fail before migration runs. The camera in the
  [ordinary switch example](./app-lifecycle.md#try-a-mission-switch) does
  exactly that, so it needs a different acquisition strategy for migration.
- Test a failed transfer. The runner becomes idle. Copper cannot undo earlier
  transfers. Arrange for a safe fallback that works even if neither graph runs.
  Run `cargo test -p cu29 --test migration` to see this case covered.
  The test in `core/cu29/tests/migration.rs` forces a failure after one
  successful move and then starts a fresh mission.

See the [mission transition reference](https://github.com/copper-project/copper-rs/wiki/Mission-Transitions)
for eligible components, ordering, cleanup and replay.
