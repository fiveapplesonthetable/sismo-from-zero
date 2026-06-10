# sismo, from zero — profiling, eBPF, and Zig, by taking one profiler apart

A profiler is a structured lie about where your program spent its time — and the whole game is making the lie cheap enough to be true. You cannot ask the CPU "which function are you in?" a million times a second without changing the answer by asking. So a profiler does something slier: it interrupts the program a few dozen times a second, writes down where the instruction pointer happens to be and how it got there, and trusts that over thousands of such snapshots the *shape* of the truth emerges — wide where time pooled, narrow where it didn't. Everything else — the hardware counters, the kernel programs, the unwinder, the symbol tables, the flame graph — exists to make that snapshot fast, accurate, and legible.

This book takes one real profiler, **sismo**, apart line by line to teach how that machinery actually works. It is long and deliberately from-scratch, and it does two things at once:

1. **A profiling education, and a Zig one.** How sampling beats instrumentation; what the **PMU** is and why it has a "fitness tracker" full of counters; the one syscall (`perf_event_open`) that arms them; why a sampled address is *wrong* and how **PEBS** fixes it; **eBPF** and its verifier from zero; **ftrace** and the scheduler; stack **unwinding** and **symbolization**; **flame graphs** and the **Perfetto** trace model. The vehicle is sismo's real source — and along the way the book teaches **Zig 0.16** just-in-time, from a first gentle look at `sample_target.zig` to the deep end of `@cImport` FFI, tagged unions, `comptime`, atomic memory orderings, and lock-free rings.
2. **The writeup of a concrete engineering artifact.** sismo is not a toy. The back half of the book is its architecture — a single binary that plays Perfetto's whole daemon fleet (service, producer, consumer) as worker threads in one process — read end to end. And [Chapter 18](docs/18-the-linux-fix.md) documents a **real Linux BPF fix we landed on the fork** (commit `9b4db31`, ~52 lines): the profiler that loaded on no 6.8 kernel, and once loaded saw only the launched pid, made to work — told through the three real verifier rejections and their fixes.

It is written for someone who knows **nothing** about profiling, perf, BPF, or Zig — only how to read code. By the end you should understand the field well enough to (a) reason about CPU, off-CPU, and heap profiling at a professional level, and (b) **read, modify, and review sismo's code line by line**, including the BPF fix.

A concrete litmus test for "did this work": the **[`perf_event_open(2)` man page](https://man7.org/linux/man-pages/man2/perf_event_open.2.html)** and **[Brendan Gregg's flame-graph and BPF writing](https://www.brendangregg.com/flamegraphs.html)** are dense if you're new to this — they assume you already know what a sample period, `precise_ip`, a group leader, an mmap ring buffer, the verifier, and CO-RE are. **This book is the on-ramp that makes them an easy read.** Chapters 1–5 build exactly that vocabulary against working code; afterwards, go read the man page and it should feel like review.

---

## How to read this

Every claim about sismo's internals is backed by a citation into the **source tree** (the `fiveapplesonthetable/sismo` fork), in the form `src/linux_bpf_capture.zig:435` inline, or `// src/path:NN` atop a snippet. You do not need the source checked out to follow along — the relevant code is quoted inline and read back in prose — but the citations are there so you (or a reviewer) can verify every claim.

> A note on line numbers: citations are against the tree at the time of writing. The quoted **symbol or function name is the reliable anchor** — `openSampler`, `on_tick`, `task_in_target_tree`, `read_advance` — so if a line number has drifted by the time you read this, search for the name and you'll land on it.

The chapters build on each other in strict dependency order, but each is self-contained enough to read alone:

| # | Chapter | What you'll learn |
|---|---------|-------------------|
| — | **README** (this file) | The thesis, the end-to-end map, the reading paths. |
| 1 | [What a profiler is](docs/01-what-a-profiler-is.md) | **Sampling vs instrumentation**, the **observer effect**, **statistical profiling**, the 1/√N accuracy law, Gregg's **99-Hz** idiom, **on-CPU vs off-CPU**, wall vs CPU time. First gentle Zig: `sample_target.zig`. |
| 2 | [The machine's fitness tracker: the PMU](docs/02-the-pmu.md) | The **PMU/PMC**, fixed vs programmable counters, **cycles/IPC/cache-misses**, **counting vs sampling mode**, **counter multiplexing** and the **scaling** correction, leader/followers. |
| 3 | [perf_event_open, the one syscall](docs/03-perf-event-open.md) | The **`perf_event_attr`** struct, **`sample_period`** vs `sample_freq`, **`precise_ip`**, per-thread/per-CPU/**system-wide** scope, **event groups** via `group_fd`, the **mmap ring buffer**. |
| 4 | [Skid, and the hardware that fixes it](docs/04-skid-and-pebs.md) | Why a sampled IP is **skidded** on an out-of-order CPU; **PEBS** (Intel) and **IBS** (AMD); the **data linear address**; the **focus lens**; honest degradation on KVM guests. |
| 5 | [eBPF from zero](docs/05-ebpf-from-zero.md) | What eBPF is; the restricted-C → bytecode → **verifier** → JIT pipeline; the verifier's four safety rules; the **map** types; **tp_btf** and **perf_event** programs; helpers; **CO-RE/BTF/libbpf**. |
| 6 | [ftrace and the scheduler timeline](docs/06-ftrace-and-scheduling.md) | Why sampling can't see **off-CPU** time; **ftrace** and **`sched_switch`/waking/wakeup**; reconstructing each thread's running/runnable/sleeping timeline; embedding **traced_probes**. |
| 7 | [Stacks and symbols](docs/07-stacks-and-symbols.md) | **Unwinding** vs **symbolization**; **frame-pointer** walking and `-fno-omit-frame-pointer`; DWARF/.eh_frame and **ORC**; **kallsyms**, **build-id**, **KASLR/ASLR**, `base_avma`, **wholesym**. |
| 8 | [Flame graphs and the Perfetto trace](docs/08-flamegraphs-and-perfetto.md) | **Folded/collapsed stacks** → **flame graph** (read top-edge-down); the **TracePacket** stream, **interning**, the **producer/service/consumer** model, **`perf_sample`** and **`sched_slice`** SQL tables. |
| 9 | [The shape of sismo](docs/09-the-shape-of-sismo.md) | The **single binary** that hosts service + producers + consumer as threads; the `record` pipeline; the showpiece data-flow diagram. Zig: **optionals** (`?T`/`orelse`) and **error unions** (`!T`/`try`/`catch`). |
| 10 | [The Linux CPU profiler I: the BPF programs](docs/10-bpf-programs.md) | `sched.bpf.c`: the two programs (**`on_sched_switch`**, **`on_tick`**), the eight **maps**, `read_advance`'s scaling diff, the **subtree filter**, in-kernel `%pB` ksym interning, the wire format. |
| 11 | [The Linux CPU profiler II: the Zig loader](docs/11-bpf-loader-zig.md) | `linux_bpf_capture.zig`: `selectCounters` by CPUID, `@embedFile` the BPF object, the counter group, `resolveSampler`'s **PEBS fallback ladder**, the ring-buffer worker thread, the callstack **interner**. Zig: the deep end. |
| 12 | [From sample to Perfetto packet](docs/12-proto-encoding.md) | The **protobuf** wire format from scratch (tags, **varints**, length-delimited); the **omit-if-zero** encoder pattern; the **iid** interning scheme; the C++ SDK shim that pours Zig-built bytes onto the wire verbatim. |
| 13 | [Scheduling and the cross-platform mirror](docs/13-cross-platform.md) | Scheduling as a third, event-driven data source; one data flow, two backends (ftrace vs **kdebug**); Zig's portability spine — `comptime`, the **`struct {}` stub idiom**, `PlatformCaps`, `check.zig`. |
| 14 | [Heap profiling](docs/14-heap-profiling.md) | The **preload** interposing client; the lock-free **double-mmap** shared-memory ring as *the* worked example of **`.acquire`/`.release`** orderings; the compile-time-asserted ABI; **`ProfilePacket`** on flush. |
| 15 | [Symbolization and the Rust bridge](docs/15-symbolization-rust-bridge.md) | The offline symbolization pass; querying the trace for nameless frames; the three-handle Rust **FFI** bridge (framehop/wholesym/disasm) behind **opaque** handles, **error sets**, and `callconv(.c)` callbacks. |
| 16 | [The build system as a Zig program](docs/16-the-build-system.md) | `build.zig` as build-as-code: the dependency graph, `switch(os_tag)` forking the whole pipeline, four languages into one binary, the external Perfetto ninja build, the **protobuf-shadow** gotcha. |
| 17 | [One sample, end to end](docs/17-one-sample-end-to-end.md) | The capstone: one real CPU sample (`perf_sample.id=636`) traced through **every** stage with numbers queried live, plus a property table mapping each value to its chapter. |
| 18 | [The Linux fix: a reviewer's guide](docs/18-the-linux-fix.md) | The real fix (commit `9b4db31`): the **three verifier rejections** on 6.8 and their fixes (`= {}`; **index masking** `i & (N-1)`; the **`real_parent` subtree walk**), the design tradeoffs, the red herrings, a review method. |
| 19 | [Capture a profile yourself](docs/19-capture-it-yourself.md) | Hands-on: build past the protobuf shadow, record a real CPU profile of a forking server as root, open and SQL-query the `.pftrace`. The real caveats: lockdown, `perf_event_paranoid`, no `--pid`, PEBS. |
| 20 | [Reading a profile: the sismo UI](docs/20-reading-the-sismo-ui.md) | Tour **every view** of `ui.sismo.dev` on the real tpd trace, with verified screenshots: the *"is this even a CPU problem?"* verdict and thread-time split, the flame graph, scheduling activity, the domain selector, the **Latency** (off-CPU) lens, the raw timeline of per-thread sample tracks, and SQL. Doubles as the worked case study. |
| A | [Zig from zero (appendix)](docs/A-zig-from-zero.md) | The systematic Zig companion: the teaching order condensed into a standalone track plus the 0.16 gotcha sheet, each entry cross-referencing where it appears in sismo. |
| — | [Glossary](docs/glossary.md) | Every bolded term, alphabetical, with teaching definitions and chapter cites. |

**Suggested reading paths.** For the **profiling education**, read 1→8 in order (the conceptual half of the book; it stands alone). For the **sismo engineering**, read 9→16 (the architecture, taught against real code). If you're **reviewing the BPF change**, read 5, 10, 11, then 18. If you just want to **use it**, jump to [Chapter 19](docs/19-capture-it-yourself.md) and keep [Chapter 17](docs/17-one-sample-end-to-end.md) (one real sample, end to end) and the [glossary](docs/glossary.md) open beside it. If you want **Zig systematically** rather than woven through, read [Appendix A](docs/A-zig-from-zero.md) first and treat the chapters as worked examples.

---

## The end-to-end map

Here is the entire journey of one CPU sample, from the PMU counter overflowing on the silicon to one cell of a flame graph in your browser. Each stage names the chapter that explains it. This is the showpiece — if you internalize one picture from this book, make it this one.

```
   ┌────────────────────────────────────────────────────────────────────────┐
   │ ON THE SILICON                                                         │
   │                                                                        │
   │   ┌──────────────┐  a programmable counter is set to overflow          │
   │   │     PMU      │  after sample_period=1_000_003 cycles               │
   │   │  cycles ctr  │  (survey) — or after each L3-miss load (focus,      │
   │   └──────┬───────┘  precise_ip=2, PEBS records the data address)       │
   │          │ overflow → NMI                              ── Ch.2, 3, 4    │
   └──────────┼─────────────────────────────────────────────────────────────┘
              ▼
   ┌────────────────────────────────────────────────────────────────────────┐
   │ IN THE KERNEL  (eBPF, loaded by the Zig side, verified by 6.8)          │
   │                                                                        │
   │   ┌─────────────────────┐   is this thread in the target's            │
   │   │  on_tick  (perf_event) │  real_parent subtree?  ── Ch.10, 18       │
   │   │  ─ read & scale ctrs   │      │ yes                                │
   │   │  ─ bpf_get_stack ──────┼──────┤ kernel stack (%pB → kallsyms iids) │
   │   │    kernel + user       │      │ + user stack + data_addr           │
   │   └───────────┬────────────┘      │            ── Ch.5, 7, 10          │
   │               ▼                                                        │
   │        ┌─────────────┐  one sismo_sample_rec per overflow              │
   │        │  BPF RINGBUF │                              ── Ch.10          │
   │        └──────┬──────┘                                                 │
   └───────────────┼─────────────────────────────────────────────────────────┘
                   │ drained without a syscall per sample
                   ▼
   ┌────────────────────────────────────────────────────────────────────────┐
   │ IN THE PROCESS  (one sismo binary: producer + service + consumer)       │
   │                                                                        │
   │   ┌──────────────────────┐  worker thread interns the callstack        │
   │   │  Capture worker (Zig) │  into a Perfetto iid          ── Ch.11      │
   │   │  ─ getOrPut callstack │                                            │
   │   │  ─ encodePerfSample ──┼──► hand-built protobuf bytes  ── Ch.12     │
   │   └───────────┬──────────┘     (varints, omit-if-zero, interned_data)  │
   │               ▼                                                        │
   │   ┌──────────────────────┐  C++ SDK shim copies the Zig bytes onto     │
   │   │  SismoSlot<N>::Trace  │  the wire verbatim            ── Ch.12     │
   │   │  AppendRawProtoBytes  │                                            │
   │   └───────────┬──────────┘                                            │
   │               ▼                                                        │
   │   ┌──────────────────────┐  the in-process Perfetto service owns       │
   │   │  traced (service)     │  the central trace buffers    ── Ch.8, 9   │
   │   └───────────┬──────────┘                                            │
   └───────────────┼─────────────────────────────────────────────────────────┘
                   │ one TracePacket per sample, flushed on stop
                   ▼
   ┌────────────────────────────────────────────────────────────────────────┐
   │ OFF DEVICE — the trace file, then analysis                              │
   │                                                                        │
   │   sismo.pftrace ──► trace_processor ──► SQL tables       ── Ch.8       │
   │                      ─ perf_sample (ts, cpu, utid, callsite)           │
   │                      ─ sched_slice (off-CPU timeline)                  │
   │                            │ offline pass fills in names  ── Ch.15     │
   │                            ▼   (wholesym, matched by build-id)         │
   │   ui.perfetto.dev  ──►  one cell of the flame graph        ── Ch.8     │
   │                         width ∝ how often that stack appeared          │
   └────────────────────────────────────────────────────────────────────────┘
```

The four bands are the spine of the whole book. The silicon makes sampling *cheap* (Part I, Chapters 2–4); eBPF makes it *programmable and accurate* in-kernel (Chapters 5, 10, 11); the single Zig/C++/Rust process turns each sample into the exact bytes of a Perfetto trace (Chapters 9, 12–16); and trace_processor turns those bytes into queryable rows and a picture (Chapter 8). [Chapter 17](docs/17-one-sample-end-to-end.md) walks one *real* sample down this exact path with live numbers.

---

## What this book claims, and what it doesn't

Where the source is unambiguous, this book quotes it and reads it back. Where something is **architecture-specific or kernel-specific**, it says so rather than pretend there's one timeless design: the number of programmable PMCs is microarchitecture-specific (a handful, often 4–8); `precise_ip` reachability depends on the event and the CPU (phrase it as "up to level 2, level 3 in special cases"); PEBS is absent on many KVM guests, so the cache focus *degrades honestly* rather than lying. Where sismo is **incomplete**, the book is plain about it: heap profiling is macOS-only today (Linux `LD_PRELOAD` is planned, Chapter 14); the user-symbolization sidecar is a temporary hack (Chapter 15).

And the central honest claim: the Linux BPF fix in [Chapter 18](docs/18-the-linux-fix.md) is *real* — a concrete contribution landed on the fork, told with its real verifier messages — but it is documented with its tradeoffs, not as a finished triumph. The parent-walk subtree filter and perf's event-inheritance differ on reparented grandchildren; the chapter says so. This book is a reviewer's-eye writeup, not a press release.

---

## Further reading

This book is the on-ramp to a handful of canonical sources — read them after (or alongside) it and they should be much easier to follow:

- **[`perf_event_open(2)`](https://man7.org/linux/man-pages/man2/perf_event_open.2.html)** (man7.org) — the syscall behind Chapters 3–4: every `perf_event_attr` field, `sample_period`/`sample_freq`, `precise_ip` levels, scoping, `inherit`, the mmap ring buffer. The [perfwiki tutorial](https://perf.wiki.kernel.org/index.php/Tutorial) is the gentler companion.
- **Brendan Gregg** — [*Flame Graphs*](https://www.brendangregg.com/flamegraphs.html), [*Off-CPU Analysis*](https://www.brendangregg.com/offcpuanalysis.html), and [*BPF binaries: BTF, CO-RE, and the future of BPF perf tools*](https://www.brendangregg.com/blog/2020-11-04/bpf-co-re-btf-libbpf.html). The intuition behind Chapters 1, 6, 8, and the 99-Hz idiom.
- **[eBPF Docs — the verifier](https://docs.ebpf.io/linux/concepts/verifier/)** and [docs.ebpf.io](https://docs.ebpf.io/) — the formal backbone of Chapters 5 and 18 (bounded loops, uninitialized reads, memory bounds, register type/range tracking).
- **[Julia Evans — *Linux tracing systems & how they fit together*](https://jvns.ca/blog/2017/07/05/linux-tracing-systems/)** — the map of ftrace vs perf vs eBPF that Chapter 6 lives inside.
- **Perfetto docs** — [Service-based model](https://perfetto.dev/docs/concepts/service-model), [TracePacket](https://perfetto.dev/docs/reference/trace-packet-proto), [Trace Processor](https://perfetto.dev/docs/analysis/trace-processor), [PerfettoSQL](https://perfetto.dev/docs/analysis/perfetto-sql-syntax), and [CPU scheduling events](https://perfetto.dev/docs/data-sources/cpu-scheduling) — the machinery Chapters 8, 12, and 13 build on.
- **[easyperf — PMU counters and profiling basics](https://easyperf.net/blog/2018/06/01/PMU-counters-and-profiling-basics)** and **Intel SDM Vol. 3B** (PEBS, §20.x) — the hardware under Chapters 2 and 4.
- **[kernel.org — the ORC unwinder](https://www.kernel.org/doc/html/latest/x86/orc-unwinder.html)** and **[MaskRay — *Stack unwinding*](https://maskray.me/blog/2020-11-08-stack-unwinding)** — the unwinding strategies of Chapter 7.

---

Now: [Chapter 1 — What a profiler is »](docs/01-what-a-profiler-is.md)
