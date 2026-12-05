# Troubleshooting Performance

This chapter is meant to be navigated. Start at the first question and follow the links.

Before you start:

- use the LAT, BW, and MEM tabs from [Adding the Console Monitor](./monitoring.md)
- if you need offline evidence, generate `stats.json` with [`log-stats`](./export-formats.md#log-statistics)

## Start Here

### Q1: Are you missing your target rate?

- [Yes](#q2-are-you-actually-rate-limited-by-config)
- [No](#q6-is-the-problem-mostly-end-of-copperlist-overhead-or-late-collapse)

### Q2: Are you actually rate-limited by config?

Check `runtime.rate_target_hz`.

- [Yes](#rate-target-is-the-limiter)
- [No](#q3-is-one-task-clearly-dominating-the-latency-tab)

### Q3: Is one task clearly dominating the latency tab?

- [Yes](#q4-can-that-task-finish-later-without-blocking-every-cycle)
- [No](#q5-do-you-have-a-long-cpu-bound-pipeline)

### Q4: Can that task finish later without blocking every cycle?

- [Yes](#background-one-task)
- [No](#parallelize-inside-one-task)

### Q5: Do you have a long CPU-bound pipeline?

Think: several pure compute stages back to back, little blocking I/O, little waiting on
hardware.

- [Yes](#enable-parallel-rt)
- [No](#reduce-logging-volume)

### Q6: Is the problem mostly end-of-CopperList overhead or late collapse?

- Large end-of-cycle overhead right away, while task latencies are acceptable:
  [Enable `async-cl-io`](#enable-async-cl-io)
- The system runs well at first, then degrades over time:
  [Enable `mmap-fsync`](#enable-mmap-fsync)
- Neither:
  [Continue to Q7](#q7-are-you-pushing-too-much-data)

### Q7: Are you pushing too much data?

Check the BW tab and `log-stats`:

- large serialized CopperLists
- high disk write rate
- one edge with large `avg_raw_bytes` or `throughput_bytes_per_sec`

- [Yes](#reduce-logging-volume)
- [No](#q8-are-you-running-out-of-buffers-or-in-flight-copperlists)

### Q8: Are you running out of buffers or in-flight CopperLists?

- Pool pressure in MEM tab:
  [Tune memory pools](#tune-memory-pools)
- Too few in-flight CopperLists for async or parallel execution:
  [Increase CopperList slots](#increase-copperlist-slots)
- Neither:
  [Reduce thread oversubscription](#reduce-thread-oversubscription)

## Outcomes

## Rate Target Is the Limiter

If `runtime.rate_target_hz` is lower than the rate you want, Copper is doing exactly what you
asked.

```ron
runtime: (
    rate_target_hz: 100,
),
```

If you need a higher rate:

- raise `rate_target_hz`
- or remove it and run at best effort

If the system starts missing deadlines after that change, go back to [Q3](#q3-is-one-task-clearly-dominating-the-latency-tab)
or [Q5](#q5-do-you-have-a-long-cpu-bound-pipeline).

## Enable `async-cl-io`

If tasks finish on time but writing each CopperList delays the next cycle,
enable async logging to move that work off the main loop. Add this entry to
the `[features]` section of your application's `Cargo.toml`:

```toml
[features]
async-cl-io = ["cu29/async-cl-io"]
```

From the application directory, repeat the workload with the feature enabled:

```bash
cargo run --features async-cl-io
```

Compare the cycle rate with your previous run. If you need a complete recording,
also check whether the logger kept up under load.

<span class="version-marker" data-version="1.4">v1.4</span>
If the logger drops a CopperList under load, it also drops any keyframe
scheduled for that cycle. [Check the recorded cycle IDs](./logging-replay.md#step-4-extract-copperlists)
for gaps. If you find gaps, [reduce the logging volume](#reduce-logging-volume)
and repeat the same workload.

<span class="version-markers"><span class="version-marker" data-version="1.1" title="Minimum patch on the 1.1 release line">v1.1.4</span> <span class="version-marker" data-version="1.2" title="Minimum patch on the 1.2 release line; also available in newer releases">v1.2.2</span></span>
Regular background tasks skip empty inputs by default:

```ron
(
    id: "heavy",
    type: "tasks::HeavyTask",
    background: true,
),
```

Empty inputs then skip dispatch. Copper still collects a completed result once,
even on an empty-input cycle, and emits an empty output until another result is
ready. Inputs arriving while a job is running are skipped. Set
`background_process_empty: true` to dispatch empty inputs. This setting defaults
to `false` and works with named pools and background anytime tasks wrapped as
regular tasks. See [background pool behavior](./thread-pools.md#background) for
a configuration example. Keyframe replay preserves a pending job's saved input
and whether its completed result has already been collected.

Good fit:

```text
src -> task_a -> task_b -> sink

The LAT tab looks acceptable, but BW shows large serialized CL cost.
```

Bad fit:

```text
src -> huge_cpu_task -> sink

The hot spot is inside huge_cpu_task itself. Moving CL serialization off-thread does not fix that.
```

Two checks after enabling it:

- if the benefit is small, your real bottleneck is elsewhere
- if the serializer now waits for free CopperLists, raise `logging.copperlist_count`

## Enable `parallel-rt`

<span class="version-marker" data-version="1.3">v1.3</span>
Use this when you have **several CPU-bound stages back to back** and want higher global
throughput.

What it does:

- keeps deterministic FIFO order per generated process stage
- lets multiple CopperLists be in flight at the same time
- turns the runtime into a stage pipeline instead of a strictly one-CL-at-a-time loop

Minimal feature forwarding:

```toml
[features]
parallel-rt = ["cu29/parallel-rt"]
```

The feature enables the executor; select `runtime.planner: (kind: Pipeline, ...)`
and reserve enough CopperLists as shown in the
[pipeline setup](./performance-basics.md#select-a-pipeline-plan), then run:

```bash
cargo run --features parallel-rt
```

Good fit:

```text
src -> cpu_a -> cpu_b -> cpu_c -> cpu_d -> sink
```

Why:

- many stages can work on different CopperLists at the same time
- no single stage is overwhelmingly larger than the others

Bad fit:

```text
src -> giant_cpu_task -> sink
```

Why:

- the giant task is still the throughput limiter
- you usually get more by optimizing or parallelizing that task directly

Also a poor fit:

```text
camera -> wait_for_io -> bridge -> sink
```

Why:

- the graph is dominated by waiting and I/O, not by a CPU pipeline

Two checks after enabling it:

- if workers look idle, you may need a larger `logging.copperlist_count`
- if throughput does not move, the graph probably lacks enough useful overlap

## Enable `mmap-fsync`

Use this when the system **runs well for a while, then starts degrading**, and you suspect the
OS is accumulating too many dirty pages from the memory-mapped logger.

What it does:

- keeps the memory-mapped logger
- adds synchronous file `sync_all()` on section flush
- trades peak throughput for more explicit writeback

Minimal feature forwarding:

```toml
[features]
mmap-fsync = ["cu29/mmap-fsync"]
```

```bash
cargo run --features mmap-fsync
```

Good fit:

```text
The robot behaves well for a while, BW looks reasonable, then the machine starts stalling.
```

Bad fit:

```text
The loop is already compute-bound from the first second.
```

After enabling it, measure the cost. If the throughput penalty is too large:

- reduce what you log
- experiment with `section_size_mib` and `slab_size_mib`
- or accept the default async writeback and provision the storage path better

## Measure the log volume and tune shedding

Measure sustained writes on the filesystem where Copper records its logs.
Use fresh files and a recording interval long enough to see whether the
initial write rate holds. On one ext4 NVMe volume, the last three
minutes of a fresh-file pass delivered about 0.61 GB/s. Later, as fio overwrote
already allocated space, a five-minute window averaged 1.43 GB/s. An SD card
on the same host sustained about 84 MB/s. Use the workload that resembles the
robot's recording session.

### Estimate sustained write speed with fio

On Linux, install `fio` and `jq` and run the following in Bash. First set
`volume` to a writable directory on the actual log filesystem. This test
needs at least 8 GiB of free space plus working headroom. It writes four fresh
2 GiB files in order, syncs every GiB and at the end of each file, and reports
the delivered rate for each pass. The scratch files are removed on exit.

```bash
volume=/path/to/log/volume
size=2GiB
(
  set -eu -o pipefail
  scratch=$(mktemp -d -- "$volume/copper-fio.XXXXXXXX")
  trap 'rm -rf -- "$scratch"' EXIT
  for pass in 1 2 3 4; do
    fio --name="pass-$pass" --filename="$scratch/$pass" --size="$size" \
      --kb_base=1000 --rw=write --bs=1MiB --ioengine=psync --iodepth=1 \
      --direct=0 --fallocate=none --fdatasync=1024 --end_fsync=1 \
      --output-format=json |
      jq -er '.jobs[0] | select(.error == 0) |
        "\(.jobname): \(.write.bw_bytes / 1048576 | round) MiB/s over \(.write.runtime / 1000) s"'
  done
)
```

If the passes finish in seconds, increase `size` within the available space
so each pass lasts several minutes. If rates keep falling, the test has yet to establish a sustained
rate. When the later passes agree, use their approximate rate in whole MiB/s
for `logging.sustained_write_mib_s`. You can leave this optional starting
estimate unset when the volume's performance varies widely.

### Read the ConsoleMon BW tab

<span class="version-marker" data-version="1.4">v1.4</span>
On Linux, open the **BW** tab in ConsoleMon. **Device busy** shows how much time the backing
block device spent doing I/O across all processes when Linux exposes that
statistic for the log filesystem. **Logger input** shows how many MiB/s Copper accepted into the
local log. Compare the two graphs over the same five-second window. The input
graph scales with traffic. Its dashed line marks your optional
`logging.sustained_write_mib_s` measurement, so bursts above it stay visible.

If device activity rises while logger input falls, check **Estimated drain**
and the dropped CopperList count. Copper may be flushing an earlier backlog
or shedding new records. Reads and writes from other processes can also keep
the drive busy. Check per-process I/O to identify competing workloads. An
NVMe drive can show 100% busy and still have capacity for parallel requests.

### Choose a drain target

<span class="version-marker" data-version="1.4">v1.4</span>
With the Linux async logger and writeback statistics enabled, start with the
[local shedding configuration](./logging-replay.md#limit-how-far-local-logging-falls-behind).
Pick the time your robot can tolerate waiting for local logs to sync after
production stops. A shorter target sheds ordinary CopperLists earlier. A
longer target lets more data accumulate and may recover more of the recording.

From a Copper 1.4 source checkout containing `cu-log-stresstest`, run
the same workload for each target. This SD example uses the `volume` directory
set above and a measured reference of 81 MiB/s. Allow at least 12 GiB of free
space per run. Substitute your measured rate and your robot's tick and payload
rates. To find the tradeoff under overload, offer more than the volume can
sustain.

```bash
for target in 200 500 1000 2000; do
  cargo run --release -p cu-log-stresstest --no-default-features \
    --features async-cl-io,writeback-stats -- "$volume" \
    --hz 30 --seconds 120 --mib-per-second 100 --sustained-write-mib-s 81 \
    --slab-mib 1024 --keyframe-interval 30 --shedding-lag-target-ms "$target" || break
done
```

Compare recovered payload MiB/s, dropped CopperLists, replayed keyframes and
the **measured** stop-through-final-sync time. Repeat in reverse order. On the
SD card above, two runs per setting gave these results (throughput is for the
final minute including shutdown sync):

| Target | Recovered payload | Stop through final sync |
| --- | --- | --- |
| 200 ms | 54.6–54.8 MiB/s | 119–151 ms |
| 500 ms | 62.8–63.4 MiB/s | 189–202 ms |
| 1 s | 66.8–67.7 MiB/s | 332–371 ms |
| 2 s | 68.2–69.0 MiB/s | 351–387 ms |

On this card, 1 second recovered most of the throughput gain and retained
every scheduled keyframe. A robot with a tighter shutdown budget might choose
500 ms. The tool prints whole-run throughput; the final-minute measurements
above exclude the initial burst.

### Baselines for a fast SSD and an SD card

These two ext4 recordings used async logging, eight CopperList slots,
30 Hz and one keyframe per second. The WD_BLACK SN8100 2 TB NVMe was offered
4,700 MiB/s for three minutes, and the USB-attached SD card was offered
100 MiB/s for four minutes. The configured write-rate estimates were 580 and
81 MiB/s respectively, based on fresh-file measurements. Each row below is
one run under deliberate overload. Recovered throughput covers the final
minute through final sync.

| Volume | Shedding target | Recovered payload | Stop through final sync | Replayed / scheduled keyframes |
| --- | --- | ---: | ---: | ---: |
| NVMe SSD | Off | 561 MiB/s | 7.87 s | 32 / 180 |
| NVMe SSD | 200 ms | 760 MiB/s | 425 ms | 180 / 180 |
| SD card | Off | 70.0 MiB/s | 435 ms | 158 / 240 |
| SD card | 200 ms | 54.0 MiB/s | 173 ms | 240 / 240 |

Choose a target whose measured shutdown time and recovered payload meet your
application's requirements on its own log volume. If your application
needs every record, run at its intended payload rate and check for zero drops
over a representative recording. Verify the drain time with realistic
background I/O and disk fill, then set `logging.shedding_lag_target_ms` in
the application's RON file.

## Background One Task

Use this when **one isolated source or task** is too slow, but it does not need to block the whole loop.

```ron
(
    id: "heavy",
    type: "tasks::HeavyTask",
    background: true,
),
```

What it means semantically:

- Copper runs that source or task on the `background` thread pool
- while it is still busy, `process()` returns `None`
- downstream tasks therefore see missing output for some cycles

Good fit:

```text
src -> heavy_optional_stage -> sink
```

Why:

- it is acceptable for the stage to sample or skip intermediate cycles

Bad fit:

```text
src -> estimator -> controller -> actuator
```

Why:

- the controller path usually needs one coherent output per cycle

If you do not declare a `background` pool, Copper creates a default one. To size it, pin it
to specific cores, or run this stage on a separate pool, see
[Thread Pools, Affinity, and Real-Time Scheduling](./thread-pools.md).

## Parallelize Inside One Task

Use this when the real bottleneck is **inside one task**, not in the DAG structure.

Typical cases:

- per-pixel or per-point computation
- large reduction or map kernels
- CPU-heavy loops that can be split cleanly

Preferred approach:

- keep the DAG simple
- use a controlled parallel loop inside the task, or a [declared thread pool](./thread-pools.md)
- measure the task again in the LAT tab

Good fit:

```text
src -> expensive_image_task -> sink
```

Bad fit:

```text
The real issue is serialized logging or OS writeback.
```

## Reduce Logging Volume

Use this when BW and `log-stats` show that the logger is simply carrying too much data.

The first lever is per-task logging:

```ron
(
    id: "fast-sensor",
    type: "tasks::FastSensor",
    logging: (enabled: false),
),
```

The second lever is global task logging:

```ron
logging: (
    enable_task_logging: false,
),
```

<span class="version-marker" data-version="1.2">v1.2</span>
If CopperLists are still needed but task-state snapshots are not, disable keyframes only:

```ron
logging: (
    enable_keyframe_logging: false,
),
```

This compiles keyframe capture out of the generated runtime while retaining CopperList and
structured logs. It also avoids attempting to freeze background work at a CopperList
boundary; the tradeoff is that replay cannot restore task state from keyframes.

Good fit:

```text
One or two high-rate edges dominate avg_raw_bytes and throughput_bytes_per_sec.
```

Bad fit:

```text
The hot spot is a CPU-heavy task, but the logged payloads are small.
```

The practical rule is simple:

- keep logging on for the edges you actually need for replay or diagnosis
- turn it off for bulky intermediate traffic first

## Increase CopperList Slots

Use this when async or parallel execution is underfilled because there are not enough
preallocated CopperLists available.

```ron
logging: (
    copperlist_count: 8,
),
```

This value is consumed by the generated runtime, so it needs to be compiled into the binary.

Good fit:

```text
async-cl-io or parallel-rt is enabled, but the runtime still behaves as if only a tiny number
of CopperLists can be active.
```

Bad fit:

```text
The graph has no useful overlap to exploit.
```

More slots help only when there is real work to overlap.

## Tune Memory Pools

Use this when the MEM tab shows pressure on pooled buffers or handles.

Good fit:

```text
handle-backed payloads stay alive across several stages and the pool remains near full.
```

Actions:

- increase pool size
- reduce payload lifetime
- reduce the number of simultaneously retained CopperLists if that is what keeps the buffers
  alive

Bad fit:

```text
The pool is healthy and the real issue is CPU or disk.
```

## Reduce Thread Oversubscription

Use this when you stacked too many concurrency mechanisms at once:

- `parallel-rt`
- several `background: true` tasks
- task-local Rayon pools or custom worker pools

Symptoms:

- throughput does not improve
- jitter gets worse
- the machine is busy, but the useful rate barely moves

The fix is usually to simplify first:

- use `parallel-rt` for DAG-level overlap
- use `background: true` for one isolated non-blocking stage
- use task-local parallelism for one hot algorithm

Do not enable all three everywhere by default.
