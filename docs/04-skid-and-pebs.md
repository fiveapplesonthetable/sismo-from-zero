# Chapter 4 — Skid, and the hardware that fixes it (PEBS/IBS)

*Prerequisite: [Chapter 3 — perf_event_open, the one syscall](03-perf-event-open.md). You can now open a sampling event and drain its ring buffer. This chapter answers the question that should be nagging you: when the counter overflows and the kernel writes down the instruction pointer, is that address actually the instruction that caused the overflow? The honest answer is "no, it's a few instructions off" — and this chapter is about why (**skid**), the hardware that fixes it (**PEBS** on Intel, **IBS** on AMD), the knob that asks for it (**precise_ip**), and how sismo spends that precision on a single sharp question: a **focus** recording.*

All file citations are under sismo's source tree at `/home/zim/dev/sismo-test/sismo`; paths like `src/focus_presets.zig:62` are against the tree at time of writing — if a line number is slightly off, the named function or struct is the reliable anchor.

---

## 4.1 The lie in the sampled address

Recall the deal from Chapter 3: you program a counter to overflow after *N* events, and on overflow the kernel records the instruction pointer (and, if you asked, a stack). A profiler then bins those IPs by function. The whole edifice rests on one assumption — that the recorded IP *is* the instruction that ticked the counter over.

On a modern out-of-order CPU, that assumption is false.

Here is the naïve mental model: the counter increments, hits its limit, the CPU stops on the very next instruction, raises an interrupt, and the kernel reads the program counter. If that were true, the IP would be exact. Three things break it, all consequences of how fast chips actually run:

1. **The pipeline is deep and out-of-order.** Dozens of instructions are in flight at once, at different stages, retiring out of program order. "The instruction that caused the overflow" is not a single well-defined point in time — by the time the counter signals, that instruction has long since left the part of the core that knows its address.
2. **The interrupt is not instantaneous.** A performance-monitoring interrupt (PMI) takes time to raise, deliver, and dispatch — tens to hundreds of cycles. The core keeps retiring instructions the whole way. The IP the handler eventually reads is wherever execution drifted *to*, not where the event happened.
3. **Speculation muddies it further.** Branch prediction means instructions execute that were never architecturally "reached"; the retirement boundary the interrupt lands near has only a loose relationship to the event that triggered it.

The distance between the instruction that caused the event and the instruction the interrupt blames is called **skid**. On a typical x86 core it is tens to a few hundred instructions. For a coarse "which function is hot" histogram, skid mostly washes out — bins are wide, and a handful of instructions of slop rarely moves a sample from one function to another. For anything sharper it is fatal:

- **Line-level or instruction-level attribution.** "Which *line* is hot" needs the IP correct to within a basic block. Skid scatters samples across a whole function and sometimes into the next one.
- **Event attribution.** "Where are my cache misses?" or "which branch mispredicts?" Skid blames an instruction that is not the load that missed and not the branch that mispredicted — it blames the unrelated instruction that happened to be retiring when the interrupt fired.
- **Data addresses.** "Which *memory address* did the missing load touch?" is unanswerable from a skidded sample. The address belongs to a specific load instruction; if you can't name the instruction, you can't name its operand.

> **The one rule of precise sampling:** a sampled IP is *statistically* fine for a width-of-a-function histogram and *useless* for anything narrower — unless the hardware itself records the address, in which case it is exact. Skid is a property of interrupt-driven sampling; the fix is to take the interrupt out of the addressing loop.

That fix is a small piece of hardware whose entire job is to write down the precise instruction *itself*, before the interrupt ever runs.

---

## 4.2 PEBS and IBS: the hardware writes the address down

The obvious question: if the interrupt is the problem, can we get the address *without* the interrupt being in the loop? Both major x86 vendors built hardware that does exactly that.

On Intel it is **PEBS** — **Precise Event-Based Sampling**. When a PEBS-capable event overflows, the CPU microcode itself captures a record at a precise instruction boundary and writes it into a dedicated buffer: the exact instruction pointer, the full architectural register file, and — for memory events — the **data linear address** (the virtual address the load or store touched), plus latency and data-source hints. This happens in microcode, decoupled from the PMI. The interrupt still fires eventually to let software drain the buffer, but the *address* was recorded by the hardware at the right instruction, not by the handler wherever execution had drifted to. The classic PEBS caveat is a constant one-instruction offset (the IP points just past the triggering instruction), which the kernel corrects; the result is what perf calls a `:pp` event, and it is exact for attribution purposes.

On AMD the equivalent is **IBS** — **Instruction-Based Sampling**. IBS works differently in spirit: instead of counting an event and sampling on overflow, it *tags* a periodically chosen instruction (or micro-op) and follows it through the pipeline, then reports a precise record for that tagged instruction — its address, whether it was a load or store, whether it missed cache, the data address, and more. Same payoff, different mechanism: the hardware names the exact instruction and its operands.

The Linux interface hides both behind one knob in `perf_event_attr`: **precise_ip**, a two-bit field with four levels of demand:

| precise_ip | Meaning | What you get |
| :--------- | :------ | :----------- |
| **0** | Arbitrary skid permitted | The skiddy IP from §4.1 — no precision asked for |
| **1** | Constant skid | Skid must be a fixed, correctable offset |
| **2** | Requested zero skid | Hardware-precise if available (PEBS/IBS); kernel uses it if it can |
| **3** | Required zero skid | Like 2 but with stronger guarantees on some events |

The numbers are a *request*, not a promise. Whether a given `precise_ip` is reachable depends on the exact event and the exact CPU: not every event is PEBS-capable, PEBS realistically tops out at level 2 (level 3 in special cases), and a virtual machine may expose no PEBS at all. So a profiler must ask high and be prepared to be told no — which is precisely the shape of sismo's sampler-open code, as we'll see in §4.4.

> Note: PEBS and IBS make the *data linear address* available, but only on the relevant memory events and only when you opt in by adding `PERF_SAMPLE_ADDR` to the sample type. A skidded (`precise_ip = 0`) event can technically set that flag, but the address it reports is meaningless — it belongs to whatever instruction the interrupt happened to land on. Data addresses are a PEBS/IBS privilege.

---

## 4.3 What a "focus" recording is

sismo's everyday recording is what its code calls the **survey**: sample on plain CPU cycles at a fixed period, capture a stack on every overflow, and read a fixed panel of counters alongside each sample. Cycles are evenly spread through execution, so a cycles-timebase histogram is a faithful map of *where time went*. The survey deliberately does **not** ask for PEBS:

```zig
// src/linux_bpf_capture.zig:1162
fn resolveSampler(focus: ?focus_presets.FocusPreset, density: ?f64) ?SamplerCfg {
    const cycles_config = @intFromEnum(linux.PERF.COUNT.HW.CPU_CYCLES);
    const p = focus orelse return .{
        .typ = .HARDWARE,
        .config = cycles_config,
        .period = 1_000_003,
        .precise_ip = 0,
    };
```

Read it off: with no focus preset (`focus orelse return ...`), the sampler is the generic `HARDWARE` cycles event, period `1_000_003` (a prime, to avoid aliasing against any periodic workload — recall Chapter 3's discussion of period vs. frequency), and `precise_ip = 0`. The survey accepts skid on purpose: a where-did-time-go histogram doesn't need instruction-exact IPs, and asking for PEBS on a cycles event narrows what hosts can record. Cheap, broad, skiddy — and that's the right trade for the default.

A **focus** recording is the opposite trade: breadth for depth. Instead of sampling on cycles, it samples *on the event you're investigating*, with PEBS precision, and a counter panel tuned to one question. The governing design idea is that a focus preset is **data, not code** — a small struct of "what to sample on, how precisely, how often":

```zig
// src/focus_presets.zig:38
pub const FocusSpec = struct {
    leader: Leader,
    /// PEBS request: 0 = arbitrary skid (off), 2 = request 0 skid.
    precise_ip: u2,
    /// Sampler period, in leader events. A prime avoids aliasing.
    period: u64,
    /// Sample the data linear address (PERF_SAMPLE_ADDR) on each overflow ...
    sample_data_addr: bool = false,
    /// Follower roles this preset needs *beyond* the survey set.
    extra_followers: []const pmu.Role = &.{},
};
```

The `leader` field names the *timebase* — the event whose overflow drives sampling. It's a tagged union (Chapter 5's Zig will dwell on these; for now read it as "one of two shapes"): either generic `cycles`, or a `role` resolved from the model-specific PMU table — say, "the L3-miss-load event on *this* CPU." That table lookup is why a focus preset can name an event by *meaning* ("last-level-cache miss on a retired load") and let the loader translate it to the raw event code this particular chip uses.

sismo ships exactly one focus preset today, and it is the canonical use of PEBS — the cache focus:

```zig
// src/focus_presets.zig:69
.cache => .{
    .leader = .{ .role = .l3_miss_load },
    .precise_ip = 2,
    .period = 2003,
    .sample_data_addr = true,
},
```

Every field is the PEBS story made concrete. The leader is `l3_miss_load` — **MEM_LOAD_RETIRED.L3_MISS**, a retired load that missed the last-level cache. Because that's the timebase, the histogram over functions and lines becomes a *direct map of where cache misses happen*, not where time happens. `precise_ip = 2` requests PEBS, because a skiddy L3-miss sample would blame the wrong instruction — the whole point is gone without precision. `period = 2003` (again a prime) is far shorter than the survey's million-plus: L3 misses are *rare* compared to cycles, so a long period would yield a handful of samples an hour; a short one keeps the rate useful. And `sample_data_addr = true` opts into `PERF_SAMPLE_ADDR`, so each precise sample carries the **data linear address** the missing load touched — the data-side attribution that only PEBS can supply.

Put plainly: a **focus lens** is a recording that points the sampler *at one microarchitectural event*, pays for hardware precision so the attribution is instruction-exact, and (for memory events) carries the address each sample touched — turning "the program is slow" into "*this* load, at *this* line, keeps missing L3 on *these* addresses." The survey tells you where time went; the focus tells you *why*.

---

## 4.4 Asking high, and falling back honestly

A focus preset asks for `precise_ip = 2`. But PEBS may not be there — most often because the host is a **KVM guest**, where the virtual PMU frequently exposes no precise sampling at all (a real-world caveat sismo hit; the same reason `perf record -e cycles:pp` fails inside many VMs). A profiler that demanded PEBS and gave up would simply not run in a VM. A profiler that *silently* dropped to skid would hand you a "cache focus" trace that is quietly a lie. sismo does neither: it asks high, falls back through the levels, and *reports what actually worked*.

The fallback lives in `openSampler`, which opens the perf event and attaches the BPF program as **one unit** — because either step can reject a precise event:

```zig
// src/linux_bpf_capture.zig:1202
fn openSampler(cpu: u32, cfg: SamplerCfg, tick_prog: *c.struct_bpf_program) ?SamplerHandle {
    var want: u2 = cfg.precise_ip;
    while (true) {
        var attr = std.mem.zeroes(linux.perf_event_attr);
        attr.type = cfg.typ;
        attr.size = @sizeOf(linux.perf_event_attr);
        attr.config = cfg.config;
        attr.sample_period_or_freq = cfg.period; // freq mode left off
        attr.flags.precise_ip = want;
```

Read the loop structure: `want` starts at the requested level and the `while (true)` retries with progressively lower precision. Before each open, the attr is rebuilt for the *current* `want`, and two flags are conditioned on precision being requested at all:

```zig
// src/linux_bpf_capture.zig:1215
        if (want > 0) attr.sample_type |= linux.PERF.SAMPLE.CALLCHAIN;
        // Data_LA only resolves on a precise event; once fallback drops precise
        // to 0 the kernel can't supply the address, so stop asking for it ...
        if (cfg.sample_data_addr and want > 0) attr.sample_type |= linux.PERF.SAMPLE.ADDR;
```

The first line is a kernel constraint worth knowing: the kernel refuses to attach a BPF program that calls `bpf_get_stack` (which sismo's `on_tick` does — Chapter 10) to a PEBS event *unless* the event carries a callchain, so `PERF_SAMPLE_CALLCHAIN` is forced on whenever precision is requested; without it the attach fails with `-EPROTO`. The second line is the §4.2 caveat encoded directly: `PERF_SAMPLE_ADDR` is only added while `want > 0`. The instant fallback drops to `precise_ip = 0`, the request for the data address is dropped too — because on a skiddy event `ctx->addr` would be garbage, and recording garbage as a "data address" would be worse than recording nothing.

The retry then walks down a level at a time, and only gives up at zero:

```zig
// src/linux_bpf_capture.zig:1220
        const rc = linux.perf_event_open(&attr, -1, @intCast(cpu), -1, 0);
        const s: isize = @bitCast(rc);
        if (s >= 0) {
            const fd: i32 = @intCast(s);
            if (c.bpf_program__attach_perf_event(tick_prog, fd)) |link| {
                return .{ .fd = fd, .link = link, .precise_ip = want };
            }
            _ = std.c.close(fd); // attach refused this event; retry lower
        }
        if (want == 0) return null;
        want -= 1;
    }
}
```

The control flow is the contract: an open *and* a successful attach at level `want` returns a handle that records `precise_ip = want` — the level that actually worked. If the open succeeds but the attach refuses (the second way a precise event gets rejected), the fd is closed and the loop retries lower. Only after `want` has been driven to 0 and still failed does it return null. On a healthy host with PEBS the first iteration succeeds at 2; on a KVM guest without it, the loop slides down to 0 and the sampler still records — skiddy, but recording.

What it does *not* do is pretend. The handle reports the precision it got, and the caller tracks the minimum across all CPUs and warns when a focus didn't get what it asked for:

```zig
// src/linux_bpf_capture.zig:578
        if (focus) |scfg| {
            if (focus != null and any_sampler and self.sampler_precise_ip < scfg.precise_ip) {
                std.debug.print(
                    "sismo record: focus sampler could not get PEBS (precise_ip {d} < {d}); " ++
                        "samples will skid — this host may not support PEBS\n",
                    .{ self.sampler_precise_ip, scfg.precise_ip },
                );
            }
        }
```

`sampler_precise_ip` is the field that propagates the truth downstream: a focus trace is only honestly "PEBS-precise" when it reached 2, and the field lets the UI keep a skid caveat when it didn't. This is the "derived, not decreed" discipline applied to a *capability*: sismo never asserts the trace is precise — it records the level the hardware granted and labels the trace accordingly.

The same restraint governs whether a focus runs at all. When a focus names an event the host's PMU table doesn't have, `resolveSampler` returns null rather than quietly substituting cycles — because a cache focus that secretly sampled cycles would mislabel time as misses. Better to refuse the recording than to ship a confident lie.

---

## 4.5 Where the precise address lands

The IP precision PEBS buys is invisible plumbing — the kernel applies the PEBS fixup before sismo's overflow handler runs, so the stack `on_tick` captures already sits on the precise instruction (Chapter 10 walks that handler). The *data* address, though, is something sismo reads explicitly. On the BPF side, one line lifts it straight out of the perf context:

```c
// src/c/sismo_bpf/sched.bpf.c:311
  e->data_addr = ctx->addr;
```

And the comment one line up states the precondition exactly: "the kernel fills `ctx->addr` only when the leader event sampled `PERF_SAMPLE_ADDR` — the cache focus; 0 else." So `data_addr` is the data linear address on a cache-focus sample and a plain zero on everything else — the survey, and any focus that fell back below `precise_ip > 0` in §4.4. The two halves of the system agree by construction: userspace only sets `PERF_SAMPLE.ADDR` when precision is real, and the kernel only fills `ctx->addr` when that flag is set.

Userspace then resolves the raw address to a human-readable region and attaches it to the sample — but *only* for a cache focus, and *only* when the address is non-zero:

```zig
// src/linux_bpf_capture.zig:746
        if (self.focus == .cache and rec.data_addr != 0) {
            data_address = rec.data_addr;
            data_symbol = self.dataRegionLabel(rec.data_addr, hdr.ts);
            self.data_frames += 1;
        }
```

`dataRegionLabel` maps the address to where it lives — `[heap]`, `[stack]`, a mapped object's basename, `[anon]` — by consulting the target's memory map (Chapter 7's symbolization machinery, applied to the data side instead of the code side). Both then ride out in the Perfetto packet, as a sismo extension to the standard `PerfSample` proto:

```zig
// src/perfetto_proto.zig:350
    if (s.data_address != 0) try w.writeUint64(20, s.data_address);
    if (s.data_symbol) |sym| try w.writeString(21, sym);
```

In wire terms: `data_address` (field 20) = the linear address, written only when non-zero; `data_symbol` (field 21) = the region label, written only when present. trace_processor surfaces them as the `perf_sample.data_symbol` column (Chapter 12 details the encoder; Chapter 8, the tables). The result is the payoff promised in §4.3: a cache-focus sample carries a callstack *and* the address it touched, on the same row — so the UI can ask, "for the L3 misses at this line, which data did they hit?" Code-correlated data attribution, riding home on a single precise sample. The whole apparatus of §4.1–§4.4 exists to make that one row trustworthy.

---

## 4.6 What you now know

- A sampled IP is **skidded** — displaced from the instruction that caused the overflow by tens to hundreds of instructions — because deep out-of-order pipelines and non-instantaneous interrupts mean the handler reads the IP wherever execution drifted *to*. Fine for a where-time-went histogram; useless for line-level, event-level, or data-address attribution.
- **PEBS** (Intel) and **IBS** (AMD) fix this in hardware: the chip itself records a precise instruction pointer, register file, and — for memory events — the **data linear address**, decoupled from the interrupt. Linux exposes both through one knob, **precise_ip** (0 skiddy, 1 constant skid, 2 zero-skid requested, 3 required), which is a request the hardware may decline.
- A sismo **survey** samples cycles, skiddy on purpose (`precise_ip = 0`, period `1_000_003`) — broad and cheap. A **focus** recording trades breadth for depth: it samples *on the event of interest* with PEBS, encoded as data (`FocusSpec`), with the **cache focus** sampling `l3_miss_load` at `precise_ip = 2`, a short prime period, and `sample_data_addr = true`.
- sismo asks high and falls back **honestly**: `openSampler` retries down the `precise_ip` levels, drops the `PERF_SAMPLE_ADDR` request once precision is lost, opens-and-attaches as one unit, and records the level that actually worked in `sampler_precise_ip` — so a trace that couldn't get PEBS (a KVM guest) still records but carries the skid caveat instead of a lie.
- The precise **data address** rides home on the same sample as the callstack: `ctx->addr` in BPF → resolved to a memory region for the cache focus → emitted as `PerfSample` fields 20/21 → a queryable `data_symbol` column. The whole chapter exists to make that one row trustworthy.

You can now open a *precise* event and trust its address — but a sampler is only half a CPU profiler. Something has to run inside the kernel on each overflow to read the counters and walk the stacks, and to do it on the scheduler's tracepoints too. That something is a small program loaded into the running kernel — which is the next chapter's subject.

[« Chapter 3 — perf_event_open, the one syscall](03-perf-event-open.md)  ·  [Chapter 5 — eBPF from zero »](05-ebpf-from-zero.md)
