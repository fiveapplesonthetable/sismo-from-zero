# Chapter 17 — One sample, end to end

*Prerequisite: Chapters 1–16. This is the capstone: a single real CPU sample — fired on a `trace_processor` worker that `tpd_server` forked — traced through **every** stage of the pipeline you have just built, with **actual numbers** queried from a real 30-second sismo profile. The whole book collapses into one concrete thread. Nothing here is invented; every value below is a query result against the trace on disk.*

The trace: `/tmp/tpd_sismo_cpu.pftrace`, a **30.6-second** survey-mode CPU profile (cycles timebase, no focus lens) of a forking server workload. It holds **68,026** stack samples in `perf_sample`, resolving to **44,861** distinct callsites over **10,417** frames and **2,113** symbols. The two processes whose subtree we profiled dominate it: `tpd_server` (**42,939** samples) and the `trace_processor` workers it forks (**25,087**). We follow one sample — `perf_sample.id = 636` — and watch it become one pixel of a flame graph.

Source tree as elsewhere: the sismo fork, paths like `src/c/sismo_bpf/sched.bpf.c:297` and `src/linux_bpf_capture.zig:751`. The trace was produced by the very binary those files build.

---

## 17.1 The overflow: a counter wraps (Chapters 2–3)

Recall the naïve design from Chapter 1 — *read `/proc/PID/stat` in a loop* — and why it loses: it can't tell you *which instruction* was running, only that the process was busy. Our sample begins instead with the mechanism from Chapters 2 and 3. A per-CPU **PMU** counter, programmed for `cpu-cycles`, has been counting down. When it overflows, the kernel raises a **perf interrupt** on that CPU.

The counter was opened by `resolveSampler`, and the period is not magic — it is *derived*:

```zig
// src/linux_bpf_capture.zig:1162
const p = focus orelse return .{
    .typ = .HARDWARE,
    .config = cycles_config,
    .period = 1_000_003,
    .precise_ip = 0,
};
```

`focus` is null here (this is a **survey** capture, not a focus lens — Chapter 4), so the leader is `PERF_COUNT_HW_CPU_CYCLES` with `period = 1_000_003` — overflow once every ~1.0 million cycles, the prime near 10⁶ chosen for the same reason Gregg picks 99 Hz: avoid lock-step with any round-numbered periodic activity. `precise_ip = 0` means *no PEBS* — there will be skid (Chapter 4), and the sample's `data_address` will be empty. We will see both confirmed below.

Our sample fired on **CPU 20** (one of 58 CPUs that produced samples) at **`ts = 2211233983356`** ns on `CLOCK_MONOTONIC` — about 0.86 s into the 30.6 s window.

---

## 17.2 In-kernel: `on_tick` fires on a forked worker (Chapters 5, 10)

The overflow does not wake userspace. It runs the **eBPF** `perf_event` program `on_tick` *in the kernel*, the verified-and-JITed callback from Chapters 5 and 10. The very first thing it does is settle the books — `read_advance` diffs every PMU counter slot against `last_pe`, scaling any interval the event was multiplexed off (Chapter 2's `enabled/running`, capped at 8×), then credits the running thread's per-task storage:

```c
// src/c/sismo_bpf/sched.bpf.c:261
struct task_struct *cur = bpf_get_current_task_btf();
__u32 tgt = target_tgid();
__u32 tgid = BPF_CORE_READ(cur, tgid);
if (tgt != 0 && !task_in_target_tree(cur, tgt))
  return 0;
```

That filter is the fix Chapter 18 documents in full. The thread running on CPU 20 was **tid 43554**, whose *own* pid is **43554** — *not* `tpd_server`'s pid (**43526**). Under the obvious design — *profile the exact pid you launched* — this sample is discarded, and a forking server records near-zero. `task_in_target_tree` instead walks `real_parent` up to 24 levels (`sched.bpf.c:158`); 43554 is a `trace_processor` worker `tpd_server` forked, so the walk reaches 43526 and the sample *counts*. (In this trace the launcher 43526 contributed 42,919 samples and worker 43554 alone contributed 234 — every one of them would have been lost.)

> **The one rule for this chapter:** every arrow is a chapter, and every number is a real query. There is nothing here you have not already seen built — you are watching it run.

---

## 17.3 In-kernel: capture the stack and ship it (Chapters 7, 10)

The sample survived the filter, so `on_tick` captures *where* the thread was. Kernel stack first — and crucially, each kernel address is resolved to a name *in the kernel* via a `%pB` kallsyms lookup, interned to an integer id, so no raw kernel address (and thus no **KASLR** slide — Chapter 7) ever crosses to userspace:

```c
// src/c/sismo_bpf/sched.bpf.c:297
struct sismo_sample_rec *e = bpf_ringbuf_reserve(&events, sizeof(*e), 0);
if (!e)
  return 0;
e->hdr.type = SISMO_EVT_SAMPLE;
e->hdr.tid = BPF_CORE_READ(cur, pid);
e->hdr.pid = tgid;
e->hdr.cpu = bpf_get_smp_processor_id();
e->data_addr = ctx->addr;
```

`ctx->addr` is the **data linear address** (Chapter 4). Because this is a survey capture with `precise_ip = 0`, the leader never sampled `PERF_SAMPLE_ADDR`, so `ctx->addr` is **0** — and indeed `perf_sample.data_address` for our sample reads **NULL**. The user stack follows via `bpf_get_stack(..., BPF_F_USER_STACK)`; the kernel-symbol ids were already committed ahead of this record as `SISMO_EVT_KSYM` definitions. The whole `sismo_sample_rec` — header, `data_addr`, cumulative `counters[]`, leaf-first user `stack[]`, and kernel `kernel_ids[]` (wire format in `sismo_bpf.h:57`) — is submitted to the 4-MiB ring buffer with `bpf_ringbuf_submit`.

The stack this sample captured, read leaf-first from the trace, is a pure page-fault path — the kernel charging a freshly-faulted anonymous page to a memory cgroup:

```
mem_cgroup_commit_charge   ← leaf (on-CPU here)
__mem_cgroup_charge
do_anonymous_page
handle_pte_fault
__handle_mm_fault
handle_mm_fault
do_user_addr_fault
exc_page_fault
asm_exc_page_fault         ← fault entry
```

This is not a contrived pick: `mem_cgroup_commit_charge` is the **third-hottest leaf** in the whole trace (1,741 samples), behind only `rep_movs_alternative` and ahead of `clear_page_erms` and `try_charge_memcg`. The workload spent real time faulting in memory, and this sample caught it mid-charge.

---

## 17.4 Userspace: the worker thread drains and interns (Chapter 11)

The ring record sits in kernel memory until the **worker thread** (Chapter 11) drains it. `workerEntry` loops `ring_buffer__consume`, which invokes `handle` per record on the *worker* thread only — the one-thread rule that keeps `ring_buffer__consume` free of concurrent access. For a `SISMO_EVT_SAMPLE`, `emitSample` runs.

Its first job is **interning** (Chapter 11): turn raw program counters into stable per-sequence integer ids so a recurring stack costs a few bytes after its first appearance.

```zig
// src/linux_bpf_capture.zig:843
const mapping_iid = self.internMapping(mm, idw) catch return 0;
const frame_iid = self.internFrame(.{ .mapping_iid = mapping_iid, .rel_pc = rel_pc, .name_iid = 0 }, idw) catch return 0;
```

Each user PC is resolved against `/proc/<pid>/maps` (Chapter 7) to a `(mapping, rel_pc)` pair, the frames are reversed to root-first, kernel ids are appended by name, and the whole chain is interned to a single **callstack iid**. Across the trace this interning collapsed millions of frame references into **44,861** unique callsites over **10,417** frames — our sample shares its callsite, **id 829**, with **382 other samples** that hit the same `mem_cgroup_commit_charge` page-fault path.

The cumulative per-thread counters are projected onto the active set — `active_slots[0]` becomes the timebase count, the rest become followers — and, since `focus != .cache`, `data_address` stays 0 and no data region is resolved.

---

## 17.5 Userspace: the sample becomes Perfetto bytes (Chapter 12)

Now the sample is encoded — by hand, in Zig, with the minimal protobuf writer from Chapter 12. `encodePerfSample` writes each field with its proto field number, *omitting any zero* (the absence-is-default discipline):

```zig
// src/perfetto_proto.zig:344
try w.writeUint32(1, s.cpu);
try w.writeUint32(2, s.pid);
try w.writeUint32(3, s.tid);
if (s.callstack_iid != 0) try w.writeUint64(4, s.callstack_iid);
if (s.timebase_count != 0) try w.writeUint64(6, s.timebase_count);
for (s.follower_counts) |fc| try w.writeUint64(7, fc);
if (s.data_address != 0) try w.writeUint64(20, s.data_address);
```

In the `fieldname (field number) = value` form: `cpu (1) = 20`, `pid (2) = 43526`, `tid (3) = 43554`, `callstack_iid (4)` = our interned stack, `timebase_count (6)` = the thread's cumulative cycles. Our sample's `data_address (20)` is **omitted entirely** — it's 0 — which is exactly why the column reads NULL downstream.

That `PerfSample` is wrapped in a `TracePacket` carrying the timestamp and the incremental-state flag, with the freshly-interned data riding along:

```zig
// src/linux_bpf_capture.zig:766
tp.writeUint64(8, hdr.ts) catch return;
tp.writeUint32(13, perfetto_proto.SEQ_NEEDS_INCREMENTAL_STATE) catch return;
if (idw.bytes().len > 0) tp.writeMessage(12, idw.bytes()) catch return;
tp.writeMessage(perfetto_proto.TP_FIELD_PERF_SAMPLE, ps) catch return;
```

`timestamp (8) = 2211233983356` — the same `bpf_ktime_get_ns()` value the BPF program stamped in §17.3, carried through untouched. These bytes are handed to the C++ SDK shim, which does *no encoding* — it only copies them into a packet on the service's buffer (`perfetto_ds.cc:208`):

```cpp
// src/c/perfetto_ds.cc:207
auto packet = ctx.NewTracePacket();
packet->AppendRawProtoBytes(packet_bytes, packet_len);
```

The packet lands in the in-process Perfetto service buffer (Chapters 8, 12), and at session stop it is flushed to `./sismo.pftrace`.

---

## 17.6 Off device: one row, one flame-graph cell (Chapter 8)

`trace_processor` ingests the `.pftrace` and decodes our packet into exactly one row of the **`perf_sample`** table (Chapter 8). Queried back, sample 636 is:

| Property | Value | Meaning (chapter) |
|---|---|---|
| `id` | **636** | the row in `perf_sample` (Ch. 8) |
| `ts` | **2211233983356** | the `bpf_ktime_get_ns()` from §17.3, untouched (Ch. 10–12) |
| `cpu` | **20** | the CPU whose counter overflowed (Ch. 2–3) |
| `cpu_mode` | unknown | survey path doesn't tag mode (Ch. 10) |
| `tid` | **43554** | a forked `trace_processor` worker (Ch. 18) |
| `pid` | **43526** | `tpd_server`, the tree root we filtered to (Ch. 18) |
| `utid` / thread | **240** / `trace_processor` | resolved thread (Ch. 8) |
| `callsite_id` | **829** | the interned page-fault stack, shared by 383 samples (Ch. 11) |
| `data_address` | **NULL** | no PEBS in survey mode → no Data_LA (Ch. 4) |
| `unwind_error` | NULL | frame-pointer walk succeeded (Ch. 7) |
| leaf frame | **`mem_cgroup_commit_charge`** | the kernel function on-CPU (Ch. 7) |

`callsite_id = 829` is a node in `stack_profile_callsite`, whose parent chain *is* the nine-frame stack from §17.3 (`stack_profile_frame` rows, each pointing at a `[kernel.kallsyms]` mapping). To draw the **flame graph** (Chapter 8), the UI folds all 68,026 samples by identical stack prefix and sizes each frame by its sample count. Our sample contributes **+1** to the `mem_cgroup_commit_charge` box and to every ancestor up the page-fault tower — one tally mark in a plateau that, summed with 382 siblings on this exact callsite (and 1,358 more reaching `mem_cgroup_commit_charge` by other paths), renders as a visibly wide rectangle near the top of the graph. That width *is* the statistical lie of Chapter 1, made true by counting: this server spent a measurable slice of its 30.6 seconds charging faulted pages to a cgroup.

---

## 17.7 The thread in one sentence

Read it as one breath, and notice that every arrow is a chapter you have already built:

> A `cpu-cycles` counter on CPU 20 overflowed after ~1,000,003 cycles → the kernel ran the verified eBPF `on_tick` → which walked `real_parent` and recognized tid 43554 as a `trace_processor` worker inside `tpd_server`'s (43526) tree → captured a nine-frame page-fault stack landing in `mem_cgroup_commit_charge`, resolved the kernel names in-kernel, and submitted a `sismo_sample_rec` to the ring buffer → the worker thread drained it, interned the stack to callsite 829, and hand-encoded a `PerfSample` proto (`cpu=20, tid=43554, ts=2211233983356`, `data_address` omitted) → the C++ shim copied those raw bytes into a `TracePacket` on the service buffer → flushed to `sismo.pftrace` → ingested as `perf_sample.id = 636` → folded into one +1 on the `mem_cgroup_commit_charge` cell of the flame graph.

Sixteen chapters; one sample; not a single invented number.

---

## 17.8 What you now know

- A **CPU sample** is a chain of mechanisms, each one a chapter: a **PMU** overflow (Ch. 2–3) → an **eBPF** `perf_event` program (Ch. 5, 10) → a **subtree filter** that makes a forking server profilable (Ch. 18) → an in-kernel **kallsyms** stack capture (Ch. 7, 10) → a **ring buffer** drained on a worker thread that **interns** the stack (Ch. 11) → a hand-rolled **`PerfSample`** proto (Ch. 12) → a `perf_sample` **row** (Ch. 8) → one cell of a **flame graph** (Ch. 8).
- The trace's identity numbers — **68,026** samples, **44,861** callsites, **10,417** frames, **2,113** symbols, `tpd_server` 42,939 / `trace_processor` 25,087 — are nothing but those chains, tallied.
- Survey mode's fingerprints are visible end to end: `period = 1_000_003`, `precise_ip = 0`, and therefore a **NULL `data_address`** — the absence is *derived*, not decreed (a cache focus would have filled field 20).
- Our sample only exists in the trace because of `task_in_target_tree` — the heart of the next chapter.

We have watched one sample run the whole gauntlet and trusted the answer. But the BPF program that filtered it was rejected three times by the kernel verifier before it ever ran — so *how do we know it is correct?* The next chapter is the reviewer's guide to the fix that made it so.

[« Chapter 16 — The build system as a Zig program](16-the-build-system.md)  ·  [Chapter 18 — The Linux fix: a reviewer's guide »](18-the-linux-fix.md)
