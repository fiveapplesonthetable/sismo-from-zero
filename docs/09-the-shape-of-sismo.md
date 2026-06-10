# Chapter 9 — The shape of sismo

*Prerequisite: all of [Part I](01-what-a-profiler-is.md). You now know how a profiler works — sampling and the PMU, `perf_event_open`, skid and PEBS, eBPF and its verifier, ftrace, unwinding and symbolization, flame graphs and the Perfetto trace model. This chapter delivers the map: how sismo packs every one of those mechanisms into **one binary**, where the **producer/consumer/service** split from Chapter 8 lives when there is no separate daemon, and how a single `record` command becomes a pipeline of threads that ends in a `.pftrace`. The key term is the **in-process service**; the central tension is that sismo is a Perfetto distribution wearing a Perfetto distribution's clothes — service, producers, consumer, and trace_processor — all inside a single process you launch from a shell.*

All file citations are against the sismo source tree at `/home/zim/dev/sismo-test/sismo`, on the `fiveapplesonthetable/sismo` fork. Paths look like `src/sismo.zig:65`. Line numbers are anchors to a symbol, not contracts — if a number has drifted, the named function is the reliable handle.

---

## 9.1 One binary, three roles

Imagine the naïve design for a profiler built on Perfetto. Perfetto ships as a fleet of daemons: `traced` (the tracing service), `traced_probes` (the ftrace producer), the workload's own SDK producer, and a `perfetto` consumer command that drives a session. The obvious way to reuse all of that is to run them the way Android does — start `traced` as a system service, start `traced_probes`, point your app at the producer socket, then run the `perfetto` CLI as the consumer. Three things make that miserable for a desktop profiling tool:

1. **Setup cost.** A user who wants to profile `./my_server` for thirty seconds should not have to launch and tear down three background daemons and reason about socket paths.
2. **Lifetime coupling.** The interesting data — CPU samples scoped to *this* workload's process subtree — has to start the instant the workload starts and stop the instant it exits. Coordinating that across four processes is a distributed-systems problem you don't want.
3. **Privilege.** BPF, `perf_event_open`, and kdebug all need elevated capability. One privileged process is auditable; four is a surface.

sismo's answer is to collapse the fleet into a **single binary** that, at runtime, plays every role at once. It is the **service** (it hosts Perfetto's `ServiceIPCHost` on a worker thread), it is the **producers** (the BPF CPU collector, the embedded `traced_probes`, the macOS samplers all run as worker threads inside the same process), and it is the **consumer** (it builds the `TraceConfig`, opens a session, starts and stops it). The workload is the only thing that runs in a separate process — sismo spawns it.

That single binary is `sismo`, and everything begins at its dispatcher.

```zig
// src/sismo.zig:65
pub fn main(init: std.process.Init) !void {
    var iter = init.minimal.args.iterate();
    _ = iter.next(); // exe path
    const cmd = iter.next() orelse {
        std.debug.print("{s}", .{help_text});
        return;
    };
```

The signature is your first taste of **Zig 0.16**. `main` does not take `[][]u8` and reach for a global allocator the way older Zig tutorials show. It takes a `std.process.Init` — a struct the runtime hands you that carries the process's argument iterator (`init.minimal.args`), an allocator (`init.gpa`), and an I/O context (`init.io`). Everything downstream threads those three values explicitly; there is no hidden global. We'll meet `init.gpa` constantly from Chapter 11 on, because in Zig *every allocating function takes an allocator argument* — there is no `malloc` waiting in the dark.

### The subcommand surface

sismo is a multitool. Its CLI has four subcommands, dispatched by string match on `argv[1]`:

| Subcommand | Handler | What it does |
|---|---|---|
| **`record`** | `record.runRecord` (`sismo.zig:80`) | The unified recorder. Spawn (or attach to) a workload, host the service + producers, write one merged trace. The subject of Chapters 9–18. |
| **`prepare`** | `prepare.runPrepare` (`sismo.zig:84`) | Launch a workload with the dormant heap client preloaded and the producer socket wired in, then `exec` into it. Pairs with `record --pid`. |
| **`snapshot`** | `snapshot.runSnapshot` (`sismo.zig:88`) | Flight-recorder client: connect to a running session as a fresh consumer, clone the ring buffer, write a file. |
| **`datasource`** | `datasource.runDatasource` (`sismo.zig:92`) | A daemonized single producer for the distributed/privileged-sidecar mode. |

There is a fifth thing you will see in the build, `check`, but it is *not* a subcommand — it is a build step (`zig build check`) that exists to force the Zig compiler to analyze every platform's code path. We'll see why that matters in [Chapter 13 — Scheduling and the cross-platform mirror](13-cross-platform.md). For this chapter, `record` is the whole story.

> Note: the dispatcher does no argument parsing beyond the subcommand token. Each handler re-iterates `init.minimal.args` and skips the first two slots itself (`sismo.zig:21-23`). This keeps the dispatcher trivial and lets each subcommand own its own flags.

---

## 9.2 The dispatcher, read line by line — optionals and errors

The dispatcher is eleven lines of logic, and it is the cleanest place in the codebase to learn three Zig features you cannot read sismo without: the **optional**, the **error union**, and exhaustive string matching. Let's read it back slowly, because these constructs appear on nearly every page that follows.

### Optionals: `?T` and `orelse`

```zig
// src/sismo.zig:69
const cmd = iter.next() orelse {
    std.debug.print("{s}", .{help_text});
    return;
};
```

`iter.next()` returns an **optional** — a `?[]const u8`, a value that is *either* a slice *or* the absence of one (`null`). Zig has no null pointers waiting to crash you; absence is in the type, and the compiler forces you to handle it. The handling operator here is **`orelse`**: "unwrap the optional; if it's `null`, evaluate the right-hand side instead." The right-hand side is a block that prints help and `return`s, so after this line `cmd` is a plain `[]const u8` with no optionality left — the absence has already been dealt with. If the user ran bare `sismo`, `iter.next()` is `null`, help prints, and `main` returns cleanly.

This is the load-bearing pattern: `x orelse <default-or-bail>`. You will see it as `orelse return null` (bail out of an optional-returning function), `orelse return false`, and `orelse break :blk` (escape a labeled block with a fallback) throughout the codebase. The complement is `if (x) |v| { ... }`, which runs the block *only* when the optional is present and binds the unwrapped value to `v`. And there is `.?`, the unchecked unwrap — it asserts "this is not null" and panics in safe builds if you're wrong. The rule of thumb sismo follows: `orelse` when absence is expected and recoverable; `.?` only when an invariant guarantees presence.

### Exhaustive string matching

```zig
// src/sismo.zig:74
if (std.mem.eql(u8, cmd, "--help") or std.mem.eql(u8, cmd, "-h") or std.mem.eql(u8, cmd, "help")) {
    std.debug.print("{s}", .{help_text});
    return;
}
if (std.mem.eql(u8, cmd, "record")) {
    return record.runRecord(init);
}
```

`std.mem.eql(u8, a, b)` is byte-slice equality — `cmd == "record"` is a category error in Zig because slices are fat pointers, not values you compare with `==`. `eql` takes the element type as its first argument (`u8`), then the two slices. Each subcommand gets one `if` that, on match, *returns the handler's result directly*. That `return record.runRecord(init)` is doing real work in the type system, which brings us to error unions.

### Error unions: `!void` and `try`

Look at the dispatcher's return type: `pub fn main(init: std.process.Init) !void`. The leading `!` makes the return type an **error union** — the function returns *either* `void` (success) *or* a value from some error set (failure). The `!` with nothing before it means "infer the error set from whatever I might propagate." `runRecord` is also `!void`, so `return record.runRecord(init)` forwards both the success and the failure: if recording fails, the error bubbles straight out of `main`, and the runtime prints it and exits non-zero. No exceptions, no error codes you might forget to check — a failure is a value the type system tracks and `try` propagates.

We don't see `try` in the dispatcher itself because it `return`s the union whole, but you'll see it everywhere downstream: `const svc = try traced.create(...)` (`cmd_record.zig:1368`) means "unwrap the success value, or on error return that error to *my* caller." It is `orelse` for errors instead of optionals — same shape, different absence.

> The one rule for reading Zig control flow: **`?` is "might be absent," `!` is "might have failed," and the two are distinct.** `orelse`/`if-capture` handle the optional; `try`/`catch` handle the error union. A function can return both at once — `!?T`, an error-union-of-optional — and sismo does exactly that for spawning the workload (§9.4). Get this distinction wrong and nothing in the codebase will read correctly; get it right and most of it reads itself.

---

## 9.3 The end-to-end data flow

Here is the showpiece — the whole of `sismo record -- ./app` on Linux, as a single picture. Every box is a thread or a process; every arrow is a handoff we'll spend the rest of Part II inside. The flow is assembled by `runRecordLinux` (`cmd_record.zig:1319`); the dispatch that gets us there is one comptime branch:

```zig
// src/cmd_record.zig:842
if (comptime builtin.os.tag == .macos) return runRecordMacos(init, &args);
if (comptime builtin.os.tag == .linux) return runRecordLinux(init, &args);
```

`comptime builtin.os.tag` is known *at compile time*, so for a Linux build the macOS branch is not "skipped at runtime" — it is deleted before the program exists. One source file, one binary per OS, no runtime cost for the road not taken. [Chapter 13](13-cross-platform.md) makes this the spine of sismo's portability.

```
                         sismo (one process)
  ┌───────────────────────────────────────────────────────────────────────┐
  │                                                                         │
  │  main thread ──── runRecordLinux ─────────────────────────────────┐    │
  │   (consumer)      │                                               │    │
  │     │             │ 1. flock session lock (sismo_paths)           │    │
  │     │             │ 2. setenv PERFETTO_PRODUCER_SOCK_NAME          │    │
  │     ▼             ▼                                                │    │
  │  ┌──────────────────────┐    binds producer + consumer sockets    │    │
  │  │  SERVICE thread      │◄───────────────────────────────────────┐│    │
  │  │  ServiceIPCHost      │    (traced.create → sismo_traced.cc)    ││    │
  │  │  owns central buffers│                                         ││    │
  │  └──────────┬───────────┘                                        ││    │
  │   producer  │  socket            shared-memory data sources       ││    │
  │   ┌─────────┼──────────────────────────┬──────────────────┐      ││    │
  │   ▼         ▼                          ▼                  ▼      ││    │
  │ ┌─────────────┐  ┌────────────────┐  ┌──────────────┐  ┌──────┐ ││    │
  │ │traced_probes│  │ BPF CPU        │  │ workload's   │  │ ...  │ ││    │
  │ │  thread     │  │  collector     │  │ track_event  │  │      │ ││    │
  │ │ (ftrace +   │  │  thread        │  │ SDK producer │  └──────┘ ││    │
  │ │  procfs)    │  │ (perf_event_   │  │ (in ./app)   │           ││    │
  │ └──────┬──────┘  │  open + eBPF   │  └──────┬───────┘           ││    │
  │        │         │  ringbuf drain)│         │                   ││    │
  │        │         └───────┬────────┘         │                   ││    │
  │        │ sched_switch    │ PerfSample       │ track slices      ││    │
  │        │ slices          │ packets          │                   ││    │
  │        └─────────────────┴──────────────────┴───────────────────┘│    │
  │                            TracePacket bytes → service buffers    │    │
  │                                       │                           │    │
  │  3. build TraceConfig (Zig) ──────────┘                           │    │
  │  4. consumer session: setup → start_blocking                      │    │
  │  5. block on self-pipe ('I' SIGINT / 'X' exit / 'T' duration)     │    │
  │  6. stop_blocking  →  flush central buffers  →  ./sismo.pftrace   │    │
  │  7. offline symbolize (perf_symbolize: trace_processor + wholesym)│    │
  └───────────────────────────────────────────────────────────────────────┘
        │ spawns (posix_spawnp, PERFETTO_PRODUCER_SOCK_NAME set)
        ▼
  ┌───────────────┐
  │  ./app        │  ← the only separate process; profiled by the BPF
  │  (workload)   │     collector via its pid subtree, may itself be an
  └───────────────┘     SDK producer emitting track_event slices
```

Read it top to bottom. The main thread *is* the consumer — it parses args, takes a flock so two `sismo record`s can't fight (`cmd_record.zig:1337`), sets the producer socket env var, then brings up the service. The service thread hosts `ServiceIPCHost` and binds the two Unix sockets. The producers — embedded `traced_probes`, the BPF CPU collector, and the workload's own SDK producer — each connect to the producer socket and push **TracePacket** bytes into the service's central buffers via shared memory. The consumer builds the config, starts the session, and then *does nothing but wait* on a self-pipe until the workload exits, the user hits Ctrl-C, or `--duration` elapses. Then it stops the session, the buffers flush to `./sismo.pftrace`, and a final offline pass resolves the raw addresses to function names.

That picture is the table of contents for Part II. The BPF collector box is [Chapters 10–11](10-bpf-programs.md). The "TracePacket bytes" arrows are [Chapter 12](12-proto-encoding.md). The `traced_probes` box and the two-backends story are [Chapter 13](13-cross-platform.md). The offline symbolize step is [Chapter 15](15-symbolization-rust-bridge.md). Heap, the fourth producer (macOS today), is [Chapter 14](14-heap-profiling.md).

### Where the producer/consumer/service split actually lives

Recall from [Chapter 8 — Flame graphs and the Perfetto trace](08-flamegraphs-and-perfetto.md) that Perfetto's model is three roles: untrusted **producers** that generate data, a central **service** (`traced`) that owns the buffers and arbitrates, and a trusted **consumer** that configures the session and reads the result. The whole point of §9.1 is that sismo *keeps that split* — it does not flatten Perfetto into a library and skip the architecture. It keeps the service, the producers, and the consumer as genuinely separate components communicating over real Unix sockets and shared memory — it just runs them as threads in one address space instead of as four processes. You get Perfetto's buffering, multiplexing, and schema for free, with none of the daemon-wrangling. The service is created here:

```zig
// src/cmd_record.zig:1368
const svc = try traced.create(prod_sock, cons_sock);
defer traced.destroy(svc);
c.sismo_init(prod_sock.ptr);
```

`traced.create` spins up the service worker thread and binds both sockets (the C++ glue is `src/c/sismo_traced.cc`, covered in [Chapter 12](12-proto-encoding.md)). `c.sismo_init` then connects *this* process to its *own* service as a producer client, so the in-process BPF collector has a producer socket to emit on. The `defer traced.destroy(svc)` is Zig's scope-exit cleanup: registered now, it runs when `runRecordLinux` returns, after every producer has been torn down by its own later-registered `defer`. Defers run in reverse order, so the producers — registered after the service — die first. That LIFO discipline is *why* the data-flow picture's teardown is correct: producers detach before the service they depend on goes away (`cmd_record.zig:1564-1567`).

---

## 9.4 The record pipeline, in code

The diagram's seven numbered steps are seven regions of one function. We'll quote the four that show a new idea; the rest you can now read on your own.

**Steps 1–2** are the flock and the env setup, already shown. **Step 3** brings up the producers conditionally — and the way it does so is the `!?T` pattern the "one rule" callout promised. Here is the workload spawn:

```zig
// src/cmd_record.zig:1395
const target = maybeSpawn(gpa, workload_cmd, workload_args, &.{
    "PERFETTO_PRODUCER_SOCK_NAME", prod_sock,
}) orelse {
    std.debug.print("sismo record: failed to spawn '{s}' — exiting\n", .{workload_cmd});
    return;
};
```

`maybeSpawn` returns `?SpawnedChild` — an *optional*, not an error union — and the call site handles `null` with `orelse { ...; return; }`. But look at how `maybeSpawn` collapses an error into that optional:

```zig
// src/cmd_record.zig:456
fn maybeSpawn(...) ?SpawnedChild {
    return maybeSpawnInner(gpa, path, args, env_kv) catch |err| {
        std.debug.print("sismo record: spawn({s}) failed: {s}\n", .{ path, @errorName(err) });
        return null;
    };
}
```

`maybeSpawnInner` is `!?SpawnedChild` — it can *fail* (allocation, `posix_spawnp` errno) *and* it can return a present-or-absent child. `maybeSpawn` uses **`catch |err|`** to turn any failure into a logged message plus `null`, flattening `!?T` down to `?T` for the caller. This is the recurring sismo idiom for "a missing data source should degrade the recording, not crash it": each producer's `init` returns an error union, the call site does `catch |err| blk: { ...; break :blk null; }`, and the result is an optional you check with `if (x) |v|` before use. You can see all three producers do exactly this — `traced_probes` (`cmd_record.zig:1382`) and the BPF collector (`cmd_record.zig:1409`) both degrade to `null` and print why, so losing scheduling data doesn't cost you CPU samples.

**Step 4**, the config and consumer session, is where the consumer role becomes concrete:

```zig
// src/cmd_record.zig:1466
const cfg_bytes = perfetto_proto.encodeTraceConfig(gpa, trace_cfg) catch |err| { ... };
defer gpa.free(cfg_bytes);
const session = c.sismo_consumer_session_create() orelse { ... };
defer c.sismo_consumer_session_destroy(session);
const setup_rc = c.sismo_consumer_session_setup(session, cfg_bytes.ptr, cfg_bytes.len);
```

The `TraceConfig` is *built in Zig* and handed to the C++ SDK as raw bytes — `encodeTraceConfig` is one of sismo's hand-written protobuf encoders ([Chapter 12](12-proto-encoding.md)). Note the data-source list assembled just above it (`cmd_record.zig:1430-1456`): sismo only names a data source in the config if its producer actually came up. `track_event` if instrumentation is on, `linux.ftrace` if `traced_probes` attached, the BPF vendor source if the collector initialized — and if *none* came up, it refuses to record an empty trace. The service activates a producer's data source only when the consumer's config names it; this is how the consumer (main thread) tells the service (worker thread) which producers (other worker threads) to switch on, all over the same Perfetto IPC you'd use across four processes.

**Step 5** is the wait. The consumer has nothing to do while data flows, so it blocks on a single `read` of a self-pipe; three event sources — the SIGINT handler, an exit-watcher thread, and an optional `--duration` timer — each write one byte (`'I'`, `'X'`, `'T'`) to wake it (`cmd_record.zig:1524-1541`). One blocking read, a `switch` on the byte, no polling. **Steps 6–7** stop the session (`stop_blocking` flushes the central buffers to disk) and run the offline symbolization pass that turns the BPF collector's raw addresses into names (`cmd_record.zig:1561`).

That is the entire shape of sismo: a dispatcher, a consumer that hosts a service and a fleet of producer threads, a spawned workload, and a `.pftrace` on the way out.

---

## 9.5 What you now know

- sismo is a **single binary** that plays Perfetto's three roles — **service**, **producers**, **consumer** — as threads inside one process, instead of as a fleet of daemons. The producer/consumer/service split from Chapter 8 is *kept*, not flattened: real sockets, real shared memory, just one address space.
- The CLI has four subcommands (`record`, `prepare`, `snapshot`, `datasource`), dispatched by `std.mem.eql` string match in `src/sismo.zig:65`; **`check`** is a build step, not a subcommand.
- Zig's **optional** (`?T`, handled with **`orelse`** and `if (x) |v|`) means "might be absent"; the **error union** (`!T`, handled with **`try`** and **`catch`**) means "might have failed." They are distinct, and a function can return both at once as `!?T` — sismo flattens that to `?T` so a missing data source degrades the recording instead of crashing it.
- The **end-to-end data flow** for `sismo record` on Linux: flock → host the **in-process service** → bring up producer threads (embedded `traced_probes`, the BPF CPU collector, the workload's SDK producer) → build the **TraceConfig** in Zig → open a consumer session → block on a self-pipe → stop, flush to `./sismo.pftrace`, and symbolize offline.
- `comptime builtin.os.tag` selects the per-OS runner at compile time (`runRecordLinux` vs `runRecordMacos`), and `defer` LIFO guarantees producers tear down before the service they depend on.

You have the map. The next chapter descends into the busiest box on it — the BPF CPU collector — and reads the two eBPF programs that run *inside the kernel* to turn a counter overflow into a sample.

[« Chapter 8 — Flame graphs and the Perfetto trace](08-flamegraphs-and-perfetto.md)  ·  [Chapter 10 — The Linux CPU profiler I: the BPF programs »](10-bpf-programs.md)
