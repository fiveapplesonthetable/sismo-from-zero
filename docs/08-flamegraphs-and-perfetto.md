# Chapter 8 — Flame graphs and the Perfetto trace

*Prerequisite: [Chapter 1](01-what-a-profiler-is.md) and [Chapter 7](07-stacks-and-symbols.md). Chapter 7 left you holding a pile of symbolized stacks — `main → parse → memcpy`, thousands of them, one per sample. This chapter answers the two questions that pile begs: how do you turn ten thousand stacks into one picture you can read in a glance (the **flame graph**), and where do those stacks actually live once sismo is done with them (the **Perfetto trace**). By the end you'll be able to read a flame graph correctly, name every actor in Perfetto's producer/consumer/service model, and know which SQL table a sismo sample lands in.*

All sismo citations are against the tree at `/home/zim/dev/sismo-test/sismo`; paths look like `src/perfetto_proto.zig:336`. Perfetto concepts trace back to the vendored schemas under `third_party/src/perfetto/protos/...`.

---

## 8.1 Ten thousand stacks, one picture

Recall the bargain from [Chapter 1](01-what-a-profiler-is.md): a sampling profiler interrupts the program N times a second and writes down the call stack each time. Over a thirty-second run at ~1000 Hz that is tens of thousands of stacks — the real tpd trace this book uses as its capstone has **68,034** of them. A single stack is legible. Ten thousand are not. You need to *collapse* them.

Imagine the naïve summary: count how many samples landed in each function, sort descending, print a table. `mem_cgroup_commit_charge: 4,210 samples. clear_page_erms: 3,991.` This is a real and useful view — it is what `perf report` shows by default — but it throws away the one thing a stack carries that a flat counter doesn't: *context*. A table tells you `memcpy` was hot. It does not tell you whether the hot `memcpy` was reached through `parse_request` or through `flush_log`, and those are completely different bugs. The whole value of capturing the *stack* and not just the *instruction pointer* is the path, and a flat table discards the path.

So keep the path, but merge stacks that share one. That is the flame graph in one sentence.

### From stacks to folded stacks

The intermediate form is the **folded stack** (also called a **collapsed stack**): one text line per *unique* stack, root-to-leaf, frames joined by semicolons, with the sample count at the end. Brendan Gregg's `stackcollapse-*.pl` scripts produce exactly this:

```
main;run_server;parse_request;memcpy   812
main;run_server;flush_log;memcpy       109
main;run_server;parse_request;validate 240
```

Three observations carry the whole technique. First, the two `memcpy` lines are kept *separate* because their paths differ — context preserved. Second, identical prefixes (`main;run_server`) are textually identical, so they will merge. Third, the count is additive: re-running the profiler and concatenating the folded files just adds counts. Folded stacks are the profiler's CSV — boring, mergeable, the universal interchange format between "I have samples" and "I have a picture."

### From folded stacks to the flame

`flamegraph.pl` reads folded stacks and draws rectangles. The rules are few, and getting them straight is the difference between reading a flame graph and being misled by one:

- **The x-axis is population, not time.** A frame's *width* is proportional to how many samples it appeared in — which, by the statistical argument of [Chapter 1](01-what-a-profiler-is.md), is proportional to the *time* spent there (including everything it called). Wide means expensive. The x-axis is **not** a timeline; left-to-right ordering is alphabetical, chosen precisely so identical subtrees sit next to each other and merge into one wide box.
- **The y-axis is stack depth.** A frame sits directly on top of its caller. Tall means deeply nested. Height costs nothing — a tall narrow tower is a deep call chain that ran briefly.
- **The top edge is where the CPU actually was.** A frame's own samples — the ones where *it* was the leaf, on-CPU, not merely an ancestor — are the part of its box not covered by any child. A wide *plateau* at the top is a hotspot: code that was itself running, not just waiting on a callee.

```
   width = fraction of samples (≈ time, incl. callees)
   ◄──────────────────────────────────────────────►
 depth ▲   ┌──────────┐
   │       │ memcpy   │  ← top edge: on-CPU here
   │   ┌───┴──────────┴───┐ ┌──────────┐
   │   │  parse_request   │ │ flush_log│
   │   ┌──────────────────┴─┴──────────┐
   │   │          run_server           │
   │   ┌───────────────────────────────┐
   ▼   │             main              │  ← root, every sample shares it
       └───────────────────────────────┘
```

Read that picture back: every sample passed through `main`, so `main` is full width. `run_server` is nearly as wide. Under it the population splits — most went through `parse_request`, a sliver through `flush_log` — and the visible top of `parse_request`'s subtree is `memcpy`, the actual hot leaf. You diagnose by scanning the top edge for wide plateaus, then reading *down* to learn how you got there.

> Note: because the axis is population and not time, a flame graph cannot show you *ordering* — it can't tell you that the expensive `memcpy` all happened in the first second. For that you need a *timeline*, which is exactly what Perfetto gives you on top of the same data, and the subject of the rest of this chapter.

The deep reason one visualization serves CPU, off-CPU, and heap profiling alike: all three reduce to "a weighted set of stacks." CPU weights by sample count, off-CPU by blocked nanoseconds ([Chapter 6](06-ftrace-and-scheduling.md)), heap by bytes allocated ([Chapter 14](14-heap-profiling.md)). Same folding, same rectangles, different weight. Build the viewer once.

---

## 8.2 Why sismo doesn't ship a flame graph

Here is the obvious question for a profiler author: you have folded stacks, `flamegraph.pl` is a few hundred lines of Perl, so why not emit an SVG and be done? sismo emits none. It writes a **Perfetto trace** — a `.pftrace` file — and leaves the rendering, the flame graph, the search box, and the SQL engine to someone else's mature UI.

The reasoning is the same "Linux-distribution-style assembly" that defines sismo (Chapter 9, [The shape of sismo](09-the-shape-of-sismo.md)): a static SVG is a dead end. It cannot be queried, it cannot be zoomed into a time range, it cannot show the scheduler timeline beside the samples, and it bakes in symbolization you might want to redo later. A Perfetto trace is a *live data model*. Open it in `ui.perfetto.dev` and you get the flame graph for free — plus a timeline, plus a SQL prompt, plus a stable schema that other tools already understand. The cost is learning Perfetto's model. The payoff is inheriting a decade of UI work and never writing a renderer.

So the rest of this chapter is that model, because to read sismo's output — and to follow the encoding chapter ([Chapter 12](12-proto-encoding.md)) — you have to know what a trace *is*.

---

## 8.3 The trace is a stream of TracePacket

The naïve mental model of a trace file is a structured document — a header, then sections, then a footer — written all at once when tracing stops. That model breaks the moment you have multiple data sources running on multiple threads emitting at high frequency: nobody can hold the whole trace in memory, and nobody can coordinate a single writer.

Perfetto's actual model is a **stream**: a trace is a length-delimited sequence of **`TracePacket`** protobuf messages, each one a self-contained, timestamped unit. A scheduler switch is a packet. A perf sample is a packet. A block of interned strings is a packet. They are appended as they happen, in roughly time order, by whoever produced them, and the file is simply their concatenation. There is no global header to keep consistent and no footer to seek back and patch.

You have already seen sismo build one. The CPU sampler's per-sample output is a `TracePacket` assembled by hand in Zig:

```zig
// src/linux_bpf_capture.zig:764
var tp = ProtoWriter.init(gpa);
defer tp.deinit();
tp.writeUint64(8, hdr.ts) catch return;
tp.writeUint32(13, perfetto_proto.SEQ_NEEDS_INCREMENTAL_STATE) catch return;
if (idw.bytes().len > 0) tp.writeMessage(12, idw.bytes()) catch return;
tp.writeMessage(perfetto_proto.TP_FIELD_PERF_SAMPLE, ps) catch return;
```

Read it off as `fieldname (field number) = value`: `timestamp (8)` is the sample's monotonic nanosecond clock; `sequence_flags (13)` is set to `SEQ_NEEDS_INCREMENTAL_STATE`; `interned_data (12)` is appended only if there is any new interned content (`idw` carries it); `perf_sample (66)` is the sample payload itself (`TP_FIELD_PERF_SAMPLE = 66`, `src/perfetto_proto.zig:309`). That is one packet. The whole CPU profile is thousands of these, streamed out as the ring buffer drains.

### Interning: say it once

Two fields in that packet — `sequence_flags` and `interned_data` — exist to solve a problem flame-graph folding solves with text. Ten thousand samples share frames, mappings, and function names. Writing the string `"mem_cgroup_commit_charge"` into every packet that touches it would bloat the trace absurdly.

Perfetto's answer is **interning**: the first time a sequence mentions a frame, mapping, or function name, the producer writes the full value into an `interned_data` block once and assigns it a small integer **interning id** (**iid**). Every later packet refers to the iid, not the string. This is the same merge-by-identity trick as folded stacks — give each unique thing one name and refer to the name — just done on the wire instead of in Perl. sismo's loader does exactly this, building up per-sequence tables of mappings, frames, and names:

```zig
// src/linux_bpf_capture.zig:871
const mapping_iid = self.internMapping(mm, idw) catch return 0;
const frame_iid = self.internFrame(.{ .mapping_iid = mapping_iid, .rel_pc = rel_pc, .name_iid = 0 }, idw) catch return 0;
```

The flag is the contract that makes this safe. **`SEQ_NEEDS_INCREMENTAL_STATE`** on a packet means "to understand me, you must have read the interned definitions earlier in my sequence." Its partner, **`SEQ_INCREMENTAL_STATE_CLEARED`** (`src/perfetto_proto.zig:313`), marks a fresh start — "forget all prior iids on this sequence; the dictionary resets here." sismo emits that cleared flag exactly once per sequence, on the packet that also carries the `PerfSampleDefaults` (the counter names and sample scope), so a consumer that joins mid-stream knows where the dictionary begins:

```zig
// src/linux_bpf_capture.zig:706
const body = perfetto_proto.encodeTracePacketBody(
    gpa, 0,
    perfetto_proto.SEQ_INCREMENTAL_STATE_CLEARED,
    perfetto_proto.TP_FIELD_TRACE_PACKET_DEFAULTS, tpd,
) catch return;
```

The full encoding mechanics — varints, length prefixes, the "omit if zero" defaults — are [Chapter 12](12-proto-encoding.md)'s job. Here the point is conceptual: **a Perfetto trace is a stream of packets, and interning plus a per-sequence dictionary keeps that stream small.**

---

## 8.4 The cast: producer, service, consumer

A stream of packets needs three roles, and Perfetto names them precisely. Get the names straight now; they recur through the rest of the book.

The naïve design would have one process write packets straight to a file. That breaks as soon as you want untrusted programs to contribute trace data without being able to read everyone else's, or to merge several data sources into one buffer, or to record continuously and snapshot on demand. Perfetto's **service-based model** splits the job into three:

| Role | Trust | Job | In sismo |
|------|-------|-----|----------|
| **Producer** | untrusted | generates packets via **data sources**, writes them into shared memory | the in-process BPF collector, traced_probes, the heap client |
| **Service** (`traced`) | trusted | owns the central buffers, arbitrates producers, multiplexes data sources | `ServiceIPCHost` on a worker thread (`src/c/sismo_traced.cc:45`) |
| **Consumer** | trusted | configures the session (the `TraceConfig`), starts/stops it, reads the finished buffers out | `Tracing::NewTrace` (`src/c/sismo_consumer.cc:52`) |

A **data source** is a named stream of packets a producer knows how to generate — `"sismo.linux_cpu_samples"` is one (`src/linux_bpf_capture.zig:44`), `linux.ftrace` is another. The **service** is the broker: producers connect to it over a Unix socket and write packets into shared memory it hands them; the service copies those into central **trace buffers**. The **consumer** is the controller: it hands the service a `TraceConfig` saying which data sources to enable and how big the buffers are, says start, says stop, and reads the buffers back as the final trace.

sismo's twist — the thing that makes it a single binary rather than a daemon you install — is that *all three roles live inside one process*. The same `sismo record` invocation hosts the service on a worker thread, runs the producers in-process, and acts as the consumer:

```cpp
// src/c/sismo_traced.cc:45
s->host = perfetto::ServiceIPCHost::CreateInstance(s->task_runner.get());
```

```cpp
// src/c/sismo_consumer.cc:52
s->session = perfetto::Tracing::NewTrace(perfetto::kSystemBackend);
```

The `kSystemBackend` is the load-bearing detail: it tells the SDK to connect to a *real* service over the producer/consumer sockets — the one sismo just stood up — rather than spinning an in-process fake. So the architecture is genuinely Perfetto's, sockets and all; it just happens to be hosted by the same binary that consumes it. Chapter 9 ([The shape of sismo](09-the-shape-of-sismo.md)) draws the full in-process topology; here is the model in the abstract:

```
   PRODUCERS (untrusted)              SERVICE (traced)            CONSUMER (trusted)
 ┌──────────────────────┐         ┌────────────────────┐       ┌───────────────────┐
 │ sismo.linux_cpu_     │  shmem  │                    │       │                   │
 │   samples (BPF) ─────┼────────►│  central trace     │       │  TraceConfig ─────┼──►
 │ linux.ftrace ────────┼────────►│  buffers           │◄──────┤  Setup/Start/Stop │
 │ sismo.heap ──────────┼────────►│  (arbitrates +     │       │                   │
 │                      │         │   multiplexes DSes)│  read │  ◄──── .pftrace   │
 └──────────────────────┘         └────────────────────┘       └───────────────────┘
        write packets               owns the buffers              drives the session
```

The consumer's `Setup` / `StartBlocking` / `StopBlocking` calls (`src/c/sismo_consumer.cc:66`, `:72`, `:77`) are the session's whole lifecycle: configure, run, drain. When `StopBlocking` returns, the service has flushed every producer and the consumer can read the buffers out to `./sismo.pftrace`.

---

## 8.5 The other half: trace_processor and the tables

A `.pftrace` is a stream of packets — compact, but not something you query with SQL directly. The other half of why sismo targets Perfetto is **trace_processor**: a library (and a shell, `trace_processor_shell`) that *ingests* a trace and exposes it as a set of SQL tables. You write **PerfettoSQL** — a SQLite dialect — against those tables, in the UI's query prompt or on the command line. Folding stacks by hand is one `GROUP BY`. Finding the hottest function is one `ORDER BY ... LIMIT`.

The ingestion is a parser: it reads every `TracePacket`, resolves the interned iids back into strings, stitches the streamed slices into intervals, and populates tables. Two of those tables are the ones sismo's CPU and scheduler paths feed, and they are worth knowing by name:

- **`perf_sample`** — one row per stack sample. Columns include `ts` (timestamp), `cpu`, `utid` (the unique thread it hit), and `callsite_id` (a pointer into the unwound, symbolized stack). This is where every packet from §8.3 lands. sismo also extends it with `data_symbol` — the memory region a cache-focus sample's data address resolved to (`src/perfetto_proto.zig:333`), so you can ask "for the L3 misses in this function, what data did they touch?"
- **`sched_slice`** — one row per interval a thread *ran* on a CPU: `ts`, `dur`, `cpu`, `utid`, `end_state`, `priority`. This is the scheduler timeline, reconstructed from the `sched_switch` tracepoint by `traced_probes` ([Chapter 6](06-ftrace-and-scheduling.md)). It is what lets the UI show on-CPU/off-CPU per thread *beside* the samples.

Around `perf_sample` sit the stack-profile tables — `stack_profile_frame`, `stack_profile_mapping`, `stack_profile_callsite` — which hold the unwound frames, the ELF mappings, and the deduplicated call sites that the interned iids resolved into. The flame graph in the UI is literally a query over those: group samples by callsite, walk the parent chain, sum the weights. sismo's full table map — `track_event → slice`, the heap path into `heap_profile_allocation`, the symbol path appending `ModuleSymbols` — is laid out in the architecture map and revisited as each subsystem arrives; the two above are the ones the CPU profiler exists to fill.

> **The one rule of this chapter.** *sismo does not own a visualization — it owns a data model.* Every design choice downstream of a sample (intern it, don't repeat strings; stream packets, don't buffer a document; emit `perf_sample`, not an SVG) follows from the decision to produce a queryable Perfetto trace rather than a picture. When something in sismo's output puzzles you, ask "which table does this become?" — the answer is almost always the explanation.

This is also the book's litmus test for the chapter: Perfetto's own docs on the service-based model, `TracePacket`, and `trace_processor` should now read as confirmation rather than introduction. The schema field numbers in those `.proto` files are the same ones sismo writes by hand in `perfetto_proto.zig`; you have already seen `perf_sample` get built field by field.

---

## 8.6 What you now know

- A **flame graph** collapses many sampled stacks into one picture: **x-axis = population ≈ time** (width, *not* a timeline; ordered alphabetically so subtrees merge), **y-axis = stack depth**, and the **top edge** is where the CPU actually was.
- The interchange form is the **folded** (**collapsed**) **stack** — one line per unique root-to-leaf path with a count — which is mergeable and weight-agnostic, so the same viewer serves CPU, off-CPU, and heap.
- sismo emits no flame graph SVG; it emits a **Perfetto trace** to inherit a mature UI, a SQL engine, and a stable schema instead of building a renderer.
- A trace is a **stream of `TracePacket`** protobufs — self-contained, timestamped units appended as they happen — and **interning** (per-sequence **iids**, governed by `SEQ_NEEDS_INCREMENTAL_STATE` / `SEQ_INCREMENTAL_STATE_CLEARED`) keeps that stream small.
- Perfetto's **service-based model** has three roles — **producer** (data sources → shared memory), **service** (`traced`, owns the buffers), **consumer** (drives the `TraceConfig`/session) — and sismo hosts all three inside one process over real sockets (`kSystemBackend`).
- **trace_processor** ingests the trace into SQL tables; sismo's CPU samples land in **`perf_sample`** (with sismo's `data_symbol` extension) and its scheduler timeline in **`sched_slice`**, with `stack_profile_*` holding the frames the flame graph queries.

You now have the concepts end to end — sampling, the PMU, the syscall, skid, eBPF, ftrace, stacks, and the trace they all flow into. The open question is no longer *what* any of these are, but *how sismo wires them together into a single working binary*: that is Part II, and it begins with the architecture.

[« Chapter 7 — Stacks and symbols](07-stacks-and-symbols.md)  ·  [Chapter 9 — The shape of sismo »](09-the-shape-of-sismo.md)
