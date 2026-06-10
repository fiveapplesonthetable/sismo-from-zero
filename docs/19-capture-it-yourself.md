# Chapter 19 — Capture a profile yourself

*Prerequisite: none strictly — but you'll get the most out of this if you've read Part I ([Chapter 1 — What a profiler is](01-what-a-profiler-is.md) through [Chapter 8 — Flame graphs and the Perfetto trace](08-flamegraphs-and-perfetto.md)). This is the hands-on chapter: build sismo from source, record a real CPU profile of a forking server, open it in the Perfetto UI, and query it with SQL. Every step you run here is a stage you already understand on paper; this chapter is where the paper becomes a `.pftrace`.*

This chapter's commands target a Linux x86-64 host (a plain KVM VM is fine). The sismo source tree referenced is the fork at `github.com/fiveapplesonthetable/sismo`, branch `fix-linux-bpf-cpu-profiler` — the branch that carries the Linux BPF fix documented in [Chapter 18 — The Linux fix: a reviewer's guide](18-the-linux-fix.md). Paths like `src/cmd_record.zig:1270` are against that tree.

---

## 19.1 Build it — and the protobuf shadow

The obvious expectation is that a Zig project builds with `zig build` and that's the end of it. sismo *almost* meets that bar — but it does not just compile Zig. The single `sismo` binary statically links a from-source Perfetto (the tracing service, `trace_processor`, the SDK), a Rust bridge (framehop + wholesym), and a BPF object compiled by Clang. The build is itself a Zig program that drives all of that — [Chapter 16 — The build system as a Zig program](16-the-build-system.md) reads it line by line. Here you only need the three commands and one gotcha.

```bash
# from the repo root
tools/install-build-deps    # pins Zig 0.16.0, Rust 1.94.0, a Perfetto SHA
tools/setup-perfetto        # gn gen — generates Perfetto's ninja build
tools/zig build sismo       # compiles Perfetto + Rust + BPF + Zig → zig-out/bin/sismo
```

`tools/zig` is a thin wrapper that runs the pinned Zig 0.16 toolchain `install-build-deps` fetched, so you do not need a system Zig. The final binary lands at `zig-out/bin/sismo` and is large (~460 MB) because it carries `trace_processor` and the Perfetto service statically.

The gotcha is real and it will stop your first build cold. sismo builds Perfetto with the **host system compiler** — `args.gn` sets `is_hermetic_clang=false` and `cc="zig cc"` (the Perfetto GN logic lives in `python/tools/build_perfetto.py`, see [Chapter 16](16-the-build-system.md)). Because the host toolchain is in play, the system's `/usr/include/google/protobuf` headers **shadow** Perfetto's bundled `buildtools/protobuf`. If your distro has `libprotobuf-dev` installed, the ninja step fails compiling protobuf with errors like `no member named 'SimpleDtoa'` or `incomplete type 'TcParseFunction'` — the older system header's include guard wins, then blocks the bundled header that actually has those symbols.

> **The one rule for building sismo on a Linux host with `libprotobuf-dev`:** move the system protobuf headers aside for the duration of the build, then restore them. Do *not* `apt remove libprotobuf-dev` — other tools depend on it.

```bash
sudo mv /usr/include/google/protobuf /usr/include/google/protobuf.bak
tools/zig build sismo
sudo mv /usr/include/google/protobuf.bak /usr/include/google/protobuf
```

This is not a toolchain bug and not a sign of a dirty checkout; it is a clean consequence of building a vendored protobuf with a host compiler whose include path already has a (different, older) protobuf. One more operational note: the Perfetto checkout is shared state, so run **exactly one build at a time** — two concurrent builds tear each other's generated protobuf files.

---

## 19.2 Why root, and the two knobs that gate capture

Imagine the naïve expectation: a profiler is a userspace tool, so you run it like any other binary and it samples your program. On Linux, three things stand between an unprivileged process and a CPU profile, and sismo runs into all three.

First, **`perf_event_open`** — the one syscall behind every counter and sampler ([Chapter 3 — perf_event_open, the one syscall](03-perf-event-open.md)) — is privileged. Second, **BPF program loading** is privileged: sismo's sampler is an eBPF `perf_event` program loaded into the kernel ([Chapter 10 — The Linux CPU profiler I: the BPF programs](10-bpf-programs.md)). Third, reading **ftrace** for the scheduling timeline needs access to `/sys/kernel/tracing` ([Chapter 6 — ftrace and the scheduler timeline](06-ftrace-and-scheduling.md)).

sismo checks for root up front and warns rather than failing cryptically later:

```zig
// src/cmd_record.zig:882
if (geteuid() != 0) {
    var unmet_buf: [3][]const u8 = undefined;
    var n_unmet: usize = 0;
    if (sched_mode == .in_process) { unmet_buf[n_unmet] = "sched"; n_unmet += 1; }
    if (cpu_mode == .in_process)   { unmet_buf[n_unmet] = "cpu";   n_unmet += 1; }
    if (heap_mode == .in_process)  { unmet_buf[n_unmet] = "heap";  n_unmet += 1; }
```

If you are not root and any privileged source is still `in_process`, sismo prints a `WARNING — running unprivileged` block (`src/cmd_record.zig:898`) listing exactly which sources will silently capture nothing, and your three options: re-run with `sudo`, move a source to an external privileged sidecar (`--external-X` + `sudo sismo datasource X`), or drop it (`--no-X`). The help text says the same thing more tersely: *"Linux requires CAP_PERFMON for perf_event_open and read access to /sys/kernel/tracing for ftrace; running with sudo is the easiest path."* (`src/cmd_record.zig:606`). Take the easy path — `sudo`.

### The two sysctl knobs

Even as root, two kernel knobs decide whether the capture you asked for is *allowed*.

**`kernel.perf_event_paranoid`** ranks how much `perf_event_open` exposes: higher is stricter. The conservative default on many distros blocks the kernel-stack sampling sismo wants. Set it permissive for the session:

```bash
sudo sysctl kernel.perf_event_paranoid=-1
```

**Kernel lockdown** is the second knob — and it is also the great red herring of this whole exercise. When the BPF verifier rejects a program, `bpf()` returns `EACCES`, which surfaces as *"BPF program load failed: Permission denied."* That phrasing screams "lockdown" or "missing capability," and it sends you chasing Secure Boot settings and reboots that change nothing. As [Chapter 18 — The Linux fix](18-the-linux-fix.md) tells in full, the `EACCES` here was the *verifier* refusing a program with an uninitialized stack read and an unbounded stack-copy loop — a code bug, not a privilege problem. The fix branch you built in §19.1 already carries the corrected BPF. If you see that message on a *different* kernel or a modified tree, read the verifier log first (Chapter 18 shows how); do not assume lockdown.

> **Note:** clear any stale lock between runs. sismo takes a `flock` session lock at `/tmp/sismo.lock` (via `sismo_paths.acquireSessionLock`); a killed run can leave it behind. `rm -f /tmp/sismo.lock` if a fresh run complains the lock is held.

---

## 19.3 Record a forking server — and why `--pid` won't help you here

Now the central command. The naïve move is to attach to an already-running PID: `sismo record --pid 12345`. On Linux, that does not exist:

```zig
// src/cmd_record.zig:682
} else if (std.mem.eql(u8, arg, "--pid")) {
    if (comptime !PlatformCaps.supports_pid_attach) {
        std.debug.print(
            "sismo record: --pid attach is not supported on {s}\n",
            .{@tagName(builtin.os.tag)},
        );
```

`PlatformCaps.supports_pid_attach` is `builtin.os.tag == .macos` (`src/cmd_record.zig:526`) — a compile-time constant, so on a Linux build the `--pid` branch is a hard rejection, not a runtime check. Attaching to a live process would need pidfd-based exit watching that isn't wired yet ([Chapter 13 — Scheduling and the cross-platform mirror](13-cross-platform.md) covers how `comptime` selects per-OS capabilities). On Linux you **spawn** the workload through sismo:

```bash
sudo zig-out/bin/sismo record --duration 30s --output ./tpd.pftrace -- \
    tpd_server /mnt/agent/tpd-data/datasets/n10
```

Everything after `--` is the workload and its argv. sismo `posix_spawnp`s it with `PERFETTO_PRODUCER_SOCK_NAME` set so it joins the in-process tracing service ([Chapter 9 — The shape of sismo](09-the-shape-of-sismo.md)), records for the `--duration`, then stops, symbolizes, and writes the trace.

### Why a *forking* server, and not just `sleep`

Pick a workload that actually forks or threads — `tpd_server`, a database, a web server. Here is the subtlety that the fix in [Chapter 18](18-the-linux-fix.md) exists to solve: the real work in a server happens in **child processes and worker threads**, not in the exact PID sismo spawned. The original BPF sampled only the launched PID, so a forking workload recorded *zero* samples. The fixed `on_tick` follows the target's process subtree via a bounded `real_parent` walk (`task_in_target_tree` in `src/c/sismo_bpf/sched.bpf.c`) — the same idea as `perf record`'s inherit. With the fix, profiling `tpd_server` captured ~68,000 samples across `tpd_server` and its `trace_processor` workers; without it, a forking workload (even `timeout cmd`) is a flat, empty flamegraph. If you profile and see no samples, the first suspicion is *the work moved to a child you aren't following* — confirm your tree is the fixed one.

The `--duration` argument accepts `30s`, `5m`, `1h`, or a bare integer of seconds (`src/cmd_record.zig:705`); a detached timer fires a `'T'` byte at the main loop's self-pipe (`src/cmd_record.zig:1215`), which sends `SIGTERM` to the workload and stops the session cleanly. Without `--duration`, recording runs until the workload exits or you press Ctrl-C. On a clean stop you'll see:

```
sismo record: trace saved to ./tpd.pftrace
```

emitted from `src/cmd_record.zig:1550`, after which sismo runs the offline symbolization pass (`perf_symbolize.symbolizeTrace`, `src/cmd_record.zig:1561`) — re-opening the trace through `trace_processor`, resolving every unsymbolized frame with wholesym, and appending the names ([Chapter 15 — Symbolization and the Rust bridge](15-symbolization-rust-bridge.md)). That is why the file is ready to read the instant the command returns.

---

## 19.4 Survey vs focus — the timebase you're sampling on

By default you get a **survey** recording: the sampler's leader event is plain CPU cycles, at a fixed prime period, with no precise-IP hardware. That period is derived, not decreed:

```zig
// src/linux_bpf_capture.zig:1164
const p = focus orelse return .{
    .typ = .HARDWARE,
    .config = cycles_config,
    .period = 1_000_003,
    .precise_ip = 0,
};
```

One sample every `1_000_003` cycles — a prime just over a million, chosen so the sampler never falls into lock-step with any round-number periodic event in the workload (the same anti-aliasing logic as Brendan Gregg's 99-Hz idiom from [Chapter 1](01-what-a-profiler-is.md), applied to a cycle count instead of a wall-clock rate). Every survey sample is an equal slice of *cycles*, which is exactly the denominator the flamegraph's width represents.

If instead you want to ask "where are my **cache misses**?", add `--focus cache`:

```bash
sudo zig-out/bin/sismo record --duration 30s --focus cache --output ./tpd.pftrace -- \
    tpd_server /mnt/agent/tpd-data/datasets/n10
```

A **focus recording** ([Chapter 4 — Skid, and the hardware that fixes it](04-skid-and-pebs.md)) changes *what is measured*: the leader becomes `MEM_LOAD_RETIRED.L3_MISS` with `precise_ip = 2` and a short period, and it requests the data linear address on every overflow:

```zig
// src/focus_presets.zig:69
.cache => .{
    .precise_ip = 2,
    .period = 2003,
    .sample_data_addr = true,
```

Now each sample is one retired load that missed L3, and PEBS hands you the *precise* instruction plus the *data address* it missed on — attribution you cannot get from skiddy cycle sampling. Scale how many samples you get with `--sample-density` (`--sample-density 8` ≈ 8× the samples, by dividing the period; `src/linux_bpf_capture.zig:1144`).

> **Note:** focus needs a *real* PMU. PEBS is frequently unavailable inside a KVM guest, and sismo refuses to silently degrade — `resolveSampler` returns `null` rather than secretly sampling cycles, *"since that would change what is measured (a cache focus that secretly sampled cycles would be a lie)"* (`src/linux_bpf_capture.zig:1155`). If `--focus cache` fails to resolve a leader, you are almost certainly on virtualized hardware without PEBS. Survey mode works on the same box because cycles need no precision assist.

One source you *cannot* capture on Linux today is heap. `PlatformCaps.supports_heap` is macOS-only (`src/cmd_record.zig:529`); the in-process heap path is `@compileError` off-macOS, and a Linux `LD_PRELOAD` client is planned but not wired ([Chapter 14 — Heap profiling](14-heap-profiling.md)).

---

## 19.5 Open it: the perf_sample track and the flamegraph

You now have `./tpd.pftrace`. Drag it onto **`ui.perfetto.dev`** (or your own `trace_processor_shell` / Perfetto build). Because sismo emits a standard Perfetto trace, you inherit the whole UI and SQL engine for free — that is the entire reason sismo targets Perfetto rather than inventing a viewer ([Chapter 8](08-flamegraphs-and-perfetto.md)).

What to look for:

| In the UI | What it is | Chapter |
|---|---|---|
| A **Perf Samples** track under your process/threads | the `sismo.linux_cpu_samples` data source's stack samples, one mark per overflow | [10](10-bpf-programs.md), [11](11-bpf-loader-zig.md) |
| **Scheduling** tracks (per-CPU, per-thread state) | ftrace `sched_switch` → `sched_slice` / `thread_state` | [6](06-ftrace-and-scheduling.md) |
| `track_event` slices (if the workload uses the SDK) | the workload's own instrumentation, merged on the same clock | [9](09-the-shape-of-sismo.md) |

Select the **Perf Samples** track for a thread, marquee-select a time range, and Perfetto renders the **flamegraph** from those samples: each frame a rectangle whose width is proportional to the fraction of samples it (and its callees) appeared in ([Chapter 8](08-flamegraphs-and-perfetto.md)). On a `tpd_server` survey you'll see the hot kernel frames the capstone walks ([Chapter 17 — One sample, end to end](17-one-sample-end-to-end.md)) — `mem_cgroup_commit_charge`, `clear_page_erms`, `try_charge_memcg`, `zap_pte_range` — sitting under the page-faulting user code. Wide plateaus at the top edge are where the CPU actually was; tall narrow towers are deep call chains that cost little.

The data source name `sismo.linux_cpu_samples` (`src/linux_bpf_capture.zig:44`) is worth knowing, because it is also how you find these rows in SQL.

---

## 19.6 Query it: perf_sample in PerfettoSQL

The flamegraph is the picture; the **`perf_sample`** table is the data. In Perfetto's *Query (SQL)* page you can count and slice the same samples the flamegraph drew. The simplest question — how many samples landed on each thread:

```sql
select t.name as thread, count(*) as samples
from perf_sample ps
join thread t using (utid)
group by t.name
order by samples desc;
```

On the `tpd_server` profile this returns the ~68 k total split across `tpd_server` (~42.9 k) and its `trace_processor` workers (~25.1 k) — the split that only exists because the subtree-following fix credits child threads ([Chapter 18](18-the-linux-fix.md)). Each `perf_sample` row carries `ts`, `cpu`, `utid`, and a `callsite_id` into the interned stack tables (`stack_profile_frame` / `stack_profile_mapping`), exactly the shape [Chapter 8](08-flamegraphs-and-perfetto.md) described. sismo's own offline symbolization queries these same tables for unsymbolized frames before appending names — the query template lives in `src/c/sismo_trace_query.cc:29` (`from __intrinsic_stack_profile_frame spf join __intrinsic_stack_profile_mapping spm ...`). When you write SQL against `perf_sample`, you are querying the literal output of the pipeline you traced through this whole book.

A useful next query — the hottest leaf frames (the top edge of the flamegraph, as a table):

```sql
select f.name as frame, count(*) as n
from perf_sample ps
join stack_profile_callsite c on ps.callsite_id = c.id
join stack_profile_frame f on c.frame_id = f.id
group by f.name order by n desc limit 20;
```

This is the flamegraph's hot frames, expressed as rows — and if you've read [Chapter 17](17-one-sample-end-to-end.md), you can take any one of these rows and run it backward through every stage to the PMU overflow that produced it.

---

## 19.7 Things to try

- **Survey then focus the same workload.** Record once with no flags, once with `--focus cache`, and compare the flamegraphs. The survey blames where *cycles* go; the cache focus blames where *L3 misses* go — frequently a completely different set of frames.
- **Crank `--sample-density`.** Run `--focus cache --sample-density 8` and watch the sample count rise. Push it high enough and the PEBS assist starts to perturb the workload it measures (`src/linux_bpf_capture.zig:1142`) — feel the overhead/fidelity trade-off from [Chapter 1](01-what-a-profiler-is.md) directly.
- **Correlate CPU with scheduling.** Find a thread that the flamegraph says is hot, then look at its **scheduling** track ([Chapter 6](06-ftrace-and-scheduling.md)): was it actually on-CPU, or blocked? On-CPU sampling and off-CPU scheduling answer different halves of "where did the time go."
- **Profile a single-threaded program.** Run a CPU-bound non-forking binary and confirm the samples land where you expect — a baseline that isolates the subtree-following behavior of §19.3.
- **Break it on purpose.** On a host *without* the [Chapter 18](18-the-linux-fix.md) fix, profile a forking server and watch it record nothing; then read the verifier log to see why. Understanding the failure is how you learn to review a BPF change.

---

## 19.8 What you now know — the whole pipeline, on one screen

You can now build sismo past the **protobuf-shadow** gotcha, and you know *why* the system headers shadow the bundled ones. You know that a Linux capture needs **root** (for `perf_event_open`, **BPF** loading, and **ftrace**), and the two knobs that gate it — **`perf_event_paranoid`** and **kernel lockdown** — and that a verifier `EACCES` is a code bug masquerading as a permission error, not lockdown. You know Linux has no **`--pid`** attach, so you **spawn** the workload, and that profiling a **forking server** only works because the sampler follows the target's process **subtree**. You know the difference between a **survey** recording (cycles, fixed prime period, no precision) and a **focus** recording (a hardware event with **PEBS** and a data address), and that focus needs a real PMU. And you know how to open the result, read its **flamegraph**, and query its **`perf_sample`** rows in PerfettoSQL — the same rows sismo's own symbolizer queries.

Trace the chain once more, the way the whole book builds it: a PMU counter overflows ([Ch 2–4](02-the-pmu.md)) → an eBPF `perf_event` program runs `bpf_get_stack` and credits the running thread in your subtree ([Ch 5](05-ebpf-from-zero.md), [10](10-bpf-programs.md), [18](18-the-linux-fix.md)) → the Zig loader's ring-buffer worker interns the callstack ([Ch 11](11-bpf-loader-zig.md)) → it's encoded by hand into a Perfetto `TracePacket` ([Ch 12](12-proto-encoding.md)) → the in-process service buffers it and writes `./tpd.pftrace` ([Ch 9](09-the-shape-of-sismo.md)) → offline symbolization names the frames ([Ch 15](15-symbolization-rust-bridge.md)) → it lands in `perf_sample` and you read it as a flamegraph ([Ch 8](08-flamegraphs-and-perfetto.md)). Every arrow was a chapter. You ran the whole thing this chapter — and you can now read, modify, and review every stage of it line by line. That was the promise.

[« Chapter 18 — The Linux fix: a reviewer's guide](18-the-linux-fix.md)  ·  [Chapter 20 — Reading a profile: the sismo UI »](20-reading-the-sismo-ui.md)
