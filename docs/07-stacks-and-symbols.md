# Chapter 7 — Stacks and symbols

*Prerequisite: [Chapter 3 — perf_event_open, the one syscall](03-perf-event-open.md) and [Chapter 5 — eBPF from zero](05-ebpf-from-zero.md). A sample hands you a single number — a program counter like `0x55a3f001c4e0` — and that number is two lies at once: it doesn't say how you got there, and it doesn't say what it is. This chapter delivers the two machines that turn that number into a named call stack: **unwinding** (the how) and **symbolization** (the what), and shows where sismo runs each — some in the kernel, some hours later, offline.*

This chapter cites sismo at the fork tree under `src/`. The load-bearing files are `build.zig`, `src/linux_proc_maps.zig`, `src/c/sismo_bpf/sched.bpf.c`, `src/perf_symbolize.zig`, and `src/symbolizer.zig`. Confirm a line number by searching for the quoted symbol if it has drifted.

---

## 7.1 What a raw sample actually contains

Recall the shape of a sample from Chapter 3: when a counter overflows, the kernel snapshots the **instruction pointer** — the address of the instruction that was about to retire — plus the thread id, a timestamp, and (if you asked for it) some counter values. One address. That is the whole of "where."

The obvious question is: why isn't that enough? If you know the instruction was at `0x55a3f001c4e0`, you know exactly where the CPU was. The trouble is that "where the CPU was" is the least useful framing of the question. `0x55a3f001c4e0` might be inside `memcpy`, and `memcpy` is called from a thousand places. The number you want is not *where* but *why*: which of your functions, through which chain of calls, ended up in `memcpy` right now. A profiler that can only tell you "30% of your time is in `memcpy`" has told you almost nothing actionable. A profiler that tells you "30% of your time is in `memcpy`, called from `serialize_row`, called from `flush_batch`" has told you where to look.

So a single IP is not a profile. A **call stack** — the IP plus the chain of return addresses below it, one per active function call, down to the thread's entry point — is. Getting from one to the other is two distinct problems, and conflating them is the single most common confusion in this whole area:

- **Unwinding**: walk from the live IP down through the stack frames, recovering the return address of each caller. The output is a list of *addresses*. Still numbers.
- **Symbolization**: take each address and find the human name it belongs to — `serialize_row`, not `0x55a3f001c4e0`. The output is *text*.

Unwinding is about the *running process's memory* at sample time. Symbolization is about the *binaries on disk* and their symbol tables. They can happen at completely different times, on completely different machines — and in sismo, deliberately, they do. Hold that split in your head; the rest of the chapter is organized around it.

> **The one rule of this chapter:** *Unwind where the memory is; symbolize where the symbols are.* Stacks must be walked live, inside or alongside the running process, because the stack only exists while the thread is on the CPU. Names can wait — the symbol tables sit in ELF files that outlive the sample. sismo unwinds in the kernel at sample time and symbolizes offline after the trace is closed, and every design decision below falls out of that one separation.

## 7.2 Unwinding, and the register the compiler wants to steal

Start with the naïve design, because it is also the fast one — when it works. On x86-64 there is a register, `%rbp`, conventionally used as the **frame pointer**: at the top of each function the compiler emits `push %rbp; mov %rsp, %rbp`, so `%rbp` points at a little two-word record on the stack — the saved caller's `%rbp`, and just above it the return address. Each frame's saved `%rbp` points at the next frame down. The frames form a **linked list**, and unwinding is the most boring loop in computing: read the return address at `[%rbp+8]`, follow `[%rbp]` to the next frame, repeat until you hit the bottom.

That is **frame-pointer unwinding**, and it is wonderful: a handful of memory reads, no metadata, fast enough to do on every single sample inside an interrupt handler. There is exactly one catch, and it is fatal if you ignore it.

`%rbp` is a perfectly good general-purpose register, and at `-O2` the compiler would rather use it to hold a variable than waste it anchoring a stack-walk nobody asked for. So by default, optimizing compilers emit `-fomit-frame-pointer`: the `push %rbp` prologue vanishes, `%rbp` holds whatever is convenient, and the linked list you were going to walk is *gone*. Walk it anyway and you get garbage — random stack words interpreted as return addresses, a "stack" that is pure noise.

This is why sismo, which unwinds with frame pointers, makes frame pointers non-negotiable for every bit of native code it compiles:

```zig
// build.zig:40-43
const c_flags_macos: []const []const u8 = &.{ "-std=c11", "-fno-omit-frame-pointer" };
const c_flags_linux: []const []const u8 = &.{ "-std=c11", "-D_GNU_SOURCE", "-fno-omit-frame-pointer" };
const cpp_flags_macos: []const []const u8 = &.{ "-std=c++17", "-fno-exceptions", "-fno-rtti", "-DNDEBUG", "-fno-omit-frame-pointer" };
const cpp_flags_linux: []const []const u8 = &.{ "-std=c++17", "-fno-exceptions", "-fno-rtti", "-DNDEBUG", "-D_GNU_SOURCE", "-fno-omit-frame-pointer" };
```

The comment two lines up says why in one breath (`build.zig:37-39`): *"`-fno-omit-frame-pointer` is mandatory: sismo's perf data source uses kernel-side frame-pointer unwinding (`UNWIND_FRAME_POINTER`), so any C/C++ frame in the call chain must keep its FP."* Every C and C++ flag list carries `-fno-omit-frame-pointer`; `flagsFor` (`build.zig:45-50`) hands one of these four lists to every C/C++ source sismo builds. The frame pointer is a contract, and the contract has to hold for *every* frame in the chain — one optimized library in the middle, compiled without it, and the walk dead-ends there. sismo can only enforce the flag on the code *it* builds, which is the honest limit of frame-pointer unwinding: it is only as good as the worst-compiled frame between the sample and the root.

### The two strategies sismo doesn't use (and why you should know them)

Frame pointers are not the only way, and real traces hit all three. When the frame pointer is omitted, you can still unwind if the binary ships **DWARF Call Frame Information** — the `.eh_frame` section, a per-PC table describing how to recover the caller's registers no matter what the optimizer did to `%rbp`. DWARF CFI is complete and correct; it is also an interpreted state machine you step per frame, far too slow to run inside a sampling interrupt at thousands of hertz. (sismo's offline Rust unwinder, `framehop` in [Chapter 15 — Symbolization and the Rust bridge](15-symbolization-rust-bridge.md), can use CFI; the in-kernel path cannot afford it.)

The kernel has a third answer for its *own* stacks: **ORC**, a stripped-down unwind format that `objtool` generates at kernel build time. It throws away DWARF's generality in exchange for being roughly an order of magnitude faster to step and reliable through interrupt frames — exactly what a kernel needs when it unwinds from inside an NMI. You don't configure ORC; it is simply how an ORC-built kernel produces the kernel half of a stack. The table earns its keep:

| Strategy | Needs | Speed | Where in sismo |
|---|---|---|---|
| **Frame pointer** | `%rbp` chain preserved (`-fno-omit-frame-pointer`) | trivial — a few loads | in-kernel, every user sample (`build.zig:40-43`) |
| **DWARF / .eh_frame** | CFI metadata in the binary | slow — a CFI state machine per frame | offline only, via `framehop` (Ch. 15) |
| **ORC** | ORC-built kernel | ~fast, interrupt-safe | the kernel half of each stack |

## 7.3 How sismo grabs the user stack: bpf_get_stack

So sismo unwinds with frame pointers — but *who* runs the walk, and *when*? Recall the rule: the stack only exists while the thread is on the CPU, so the walk has to happen at sample time, in kernel context, before the sampled thread is scheduled away. That is precisely the moment the BPF `on_tick` program runs (Chapter 5 introduced it; Chapter 10 dissects it). One helper does the work:

```c
// src/c/sismo_bpf/sched.bpf.c:315-316
long n = bpf_get_stack(ctx, e->stack, sizeof(e->stack), BPF_F_USER_STACK);
e->hdr.nr_frames = (n > 0) ? (__u32)(n / 8) : 0;
```

`bpf_get_stack` is the kernel doing the frame-pointer walk on your behalf and copying the resulting return addresses into the buffer `e->stack`. The flag `BPF_F_USER_STACK` (defined at `sched.bpf.c:30-31`) says *walk the user-space stack*, not the kernel one. The return value `n` is a byte count; on x86-64 each address is eight bytes, so `n / 8` is the **frame count** — that's the "derived, not decreed" reading of the magic `8`. These addresses are still raw absolute PCs; not one has a name yet. Symbolization is somebody else's job, hours from now.

Note what is *absent*: there is no DWARF, no CFI, no symbol lookup here. The kernel walks the `%rbp` chain — which is exactly why §7.2's build flag is load-bearing — fills a flat array of `u64` addresses, and moves on. Fast enough to run on every overflow.

## 7.4 The kernel half, and a symbol that never escapes the kernel

A sample that fired while the thread was down in a syscall has *two* stacks: the user frames above, and the kernel frames the tick interrupted. sismo captures the kernel half with the same helper and no flag (`sched.bpf.c:282`), so the walk runs on the kernel stack instead.

But here the symbolization story diverges sharply, and the reason is a security property worth stating plainly. Kernel addresses are randomized at boot by **KASLR** — Kernel Address Space Layout Randomization — so a raw kernel PC like `0xffffffff8127a410` is meaningless without the boot-time slide, and that slide is exactly the secret KASLR exists to hide. Ship raw kernel addresses in a trace file and you have leaked the slide to anyone who reads the file. So sismo refuses to: it resolves kernel addresses to *names* in the kernel, at capture time, and lets only the names out.

The kernel offers a tidy mechanism for this. Its `bpf_snprintf` helper understands a `%pB` format specifier that means "the kallsyms symbol for this return address":

```c
// src/c/sismo_bpf/sched.bpf.c:136-141
// %pB: kallsyms symbol for a return address (it subtracts 1 before the
// lookup). Emits "name+0xoff/0xsize"; userspace keeps the bare name.
__u64 args[1] = {addr};
bpf_snprintf(k->name, sizeof(k->name), "%pB", args, sizeof(args));
bpf_ringbuf_submit(k, 0);
```

`%pB` consults **kallsyms** — the kernel's own table mapping its code addresses to function names, the in-memory cousin of `/proc/kallsyms` — and writes a string like `mem_cgroup_commit_charge+0x21/0x90`. The address went *in*; only the name comes *out*. The `+0x21` is the offset into the function (kept out of the final trace; userspace keeps the bare name). The detail in the comment — *"it subtracts 1 before the lookup"* — is not pedantry: a return address points at the instruction *after* the call, which on the last frame can spill into the next function's range, so the unwinder backs up one byte before asking "what function is this?" Every unwinder does this; `%pB` does it for you.

### Interning: resolve a name once, ship an id

Naïvely you would call `%pB` for every kernel address in every sample. But the same dozen kernel functions appear in thousands of samples, and `bpf_snprintf` is not free. So sismo **interns** kernel symbols — assigns each address a small integer id the first time it sees it, ships the name once, and thereafter ships only the id:

```c
// src/c/sismo_bpf/sched.bpf.c:118-131
static __always_inline __u32 resolve_ksym(__u64 addr) {
  __u32 *idp = bpf_map_lookup_elem(&ksym_ids, &addr);
  if (idp)
    return *idp;
  __u32 zero = 0;
  __u64 *next = bpf_map_lookup_elem(&ksym_next, &zero);
  if (!next)
    return 0;
  __u32 id = (__u32)__sync_fetch_and_add(next, 1) + 1;
  bpf_map_update_elem(&ksym_ids, &addr, &id, BPF_ANY);
```

`ksym_ids` is an `LRU_HASH` map from address to id (`sched.bpf.c:85-90`); a hit returns the existing id, a miss mints a new one (`ksym_next` is the monotonic counter, `sched.bpf.c:92-97`) and falls through to the `%pB` lookup we just read. The id `0` is reserved for "unresolved." When `on_tick` walks the kernel stack it calls `resolve_ksym` per frame and stores only the ids in the sample (`sched.bpf.c:290-294`), having emitted any *new* name definitions to the ring buffer just ahead of the sample that uses them (`sched.bpf.c:273-277`). This is the in-kernel mirror of the user-space interning you'll meet in Chapter 11 — same idea, same payoff: pay for a name once, reference it for free forever after.

## 7.5 The user half, symbolized offline: maps, build-ids, and the address you keep

Now the other half. User-space symbolization is harder than kernel symbolization for a structural reason: there is no single `kallsyms`. Every shared library, the main executable, every `dlopen`'d plugin — each is its own ELF file with its own symbol table, loaded at its own address, and that address is randomized per-process by **ASLR**. So before you can name a user PC you must answer two questions: *which file is this address in*, and *where in that file*.

The answer to both lives in `/proc/<pid>/maps`, the kernel's per-process inventory of every memory mapping. sismo parses it (`src/linux_proc_maps.zig:63`) keeping only the executable, file-backed mappings — the ones a PC can actually land in — and for each records the address range, the file path, and two more things that matter enormously:

```zig
// src/linux_proc_maps.zig:18-32 (fields)
pub const Mapping = struct {
    start: u64,
    end: u64,
    offset: u64,
    /// avma of the file's lowest mapping (where the ELF image base loads).
    base_avma: u64,
    path: []const u8, // borrowed from Maps.arena
    /// Raw GNU build-id bytes, or empty if the file has none / is unreadable.
    build_id: []const u8,
};
```

The **build-id** is the keystone. It is a unique hash baked into each ELF — sismo reads it straight out of the `PT_NOTE` / `NT_GNU_BUILD_ID` program header (`readBuildId`, `linux_proc_maps.zig:158`) — and it is how the offline symbolizer guarantees it is reading the *exact same binary* that was running. Match by path alone and a `libc.so.6` that was upgraded between recording and symbolizing silently gives you wrong names; match by build-id and a mismatch is *detected*, not papered over. The build-id matters so much that when an ELF has none, sismo synthesizes a stable one from the path (`synthBuildId`, `linux_proc_maps.zig:216`) — because trace_processor's symbolization query *drops* any mapping with an empty build-id (`linux_proc_maps.zig:28-31`).

### base_avma, and the one address sismo decides to keep

The second field, `base_avma`, is where the **ASLR** slide gets cancelled. The runtime address of a symbol is its file-relative address plus wherever the loader happened to put the image. The slide is per-process noise; the file-relative address is the stable thing the symbol table is keyed on. `base_avma` is "the avma of the file's lowest mapping" — where the ELF image base landed this run — so `pc - base_avma` is the **image-relative address**, valid for position-independent and fixed binaries alike (`linux_proc_maps.zig:22-26`).

Here is the subtle, deliberate choice. sismo does *not* subtract the base in the kernel. When it interns a user frame, the `rel_pc` it stores is the *absolute* PC, paired with `load_bias = base_avma`:

```zig
// src/linux_bpf_capture.zig:867-872
// rel_pc is the absolute pc; paired with load_bias = base_avma
// (see internMapping), `rel_pc - load_bias` is the image-relative
// address the symbolizer resolves, with a positive per-module base.
const rel_pc = pc;
const mapping_iid = self.internMapping(mm, idw) catch return 0;
const frame_iid = self.internFrame(.{ .mapping_iid = mapping_iid, .rel_pc = rel_pc, .name_iid = 0 }, idw) catch return 0;
```

The frame goes into the trace carrying a *name_iid of 0* — no name — and the absolute address plus its module's load base. The subtraction is deferred to the offline pass, where it can be matched against the on-disk binary by build-id. The capture path's job is finished the moment it has named the *module* and recorded the *number*; it never opens a single ELF symbol table.

## 7.6 The offline pass: trace_processor → wholesym → ModuleSymbols

So the trace lands on disk with user frames that have addresses and module identities but no names. The promise of §7.1 — symbolize where the symbols are, when you can afford it — is kept by one module, `src/perf_symbolize.zig`, which runs after the recording is closed. Its shape is a clean three-stage pipeline:

```
┌──────────────────┐   (name, build_id,     ┌──────────────┐   resolve(rel_pc)  ┌──────────────────┐
│ .pftrace on disk │──  rel_pc, load_bias) ──▶│  wholesym    │── func + file +  ──▶│  ModuleSymbols   │
│  (perf_sample,   │   per unsymbolized      │  (Rust, by    │   line per addr   │  packets appended │
│   stack frames)  │   frame, via            │  build-id)    │                   │  back to trace,   │
│                  │   trace_processor SQL   │              │                   │  matched by       │
└──────────────────┘                         └──────────────┘                   │  (build_id,addr)  │
                                                                                 └──────────────────┘
```

Stage one asks the trace what it doesn't know. trace_processor (the Perfetto SQL engine of [Chapter 8 — Flame graphs and the Perfetto trace](08-flamegraphs-and-perfetto.md)) is linked in as a C++ library and queried through a thin FFI (`sismo_trace_query_unsymbolized`, declared at `perf_symbolize.zig:41-53`); its callback fires once per unsymbolized frame, handing back the module name, build-id, `rel_pc`, and `load_bias` (`perf_symbolize.zig:43-50`) — exactly the four values §7.5 took such care to store.

Stage two is where the on-disk ELF finally gets opened. sismo registers each module with **wholesym**, a Rust symbolization library reached through `src/symbolizer.zig`, and the address convention from §7.5 pays off precisely:

```zig
// src/perf_symbolize.zig:549-554
// base_avma = load_bias makes the bridge's `rel = avma - base_avma`
// equal `rel_pc - load_bias`, the module-relative address wholesym wants.
var max_pc: u64 = m.load_bias;
for (m.rel_pcs.items) |pc| max_pc = @max(max_pc, pc);
const end_avma = max_pc + 1;
```

The module is added at `[load_bias, end_avma)` (`perf_symbolize.zig:560`), and then each absolute `rel_pc` is resolved (`perf_symbolize.zig:578`) — wholesym computes `rel_pc - load_bias` internally, the image-relative address, looks it up in the binary identified *by build-id*, and returns a function name and, if the ELF carries DWARF debug info, a source file and line (`perf_symbolize.zig:587-591`). No debug info? You still get the function name from the symbol table; only the file and line go missing. The Rust bridge that makes wholesym callable from Zig — opaque handles, error-union FFI, the `librust_bridge.a` static library — is the whole subject of [Chapter 15 — Symbolization and the Rust bridge](15-symbolization-rust-bridge.md); here it is enough to know it returns text for an address.

Stage three writes the names *back into the trace*. Each resolved name becomes an `AddressSymbols` entry under a `ModuleSymbols` packet (the field tags are inlined at `perf_symbolize.zig:31-39`), keyed by build-id and image-relative address — and trace_processor, on the next load, matches those packets back onto the original frames by exactly that `(build_id, address)` pair (`perf_symbolize.zig:10-12`). The frame that left §7.5 as a bare number comes back a named line in a flame graph. That is the loop closed.

> **Note:** symbolization is best-effort and fails *loudly* by design. A module whose binary can't be found, or whose build-id doesn't match the on-disk file, simply resolves to nothing — `addModule` registers the range, the load fails, and those frames stay numeric (`perf_symbolize.zig:560-564`). sismo captures *why* into a per-module diagnostic so it can guide you afterward, rather than silently inventing a name. A wrong name is worse than no name; the build-id discipline is what makes "no name" the failure mode instead of "wrong name."

## 7.7 What you now know

- A sample gives you one **instruction pointer**; a profile needs a **call stack**, and getting there is two separate jobs: **unwinding** (addresses) and **symbolization** (names).
- **Frame-pointer unwinding** walks the `%rbp` linked list — trivial and fast, but only if every frame kept its frame pointer, which is why sismo compiles all native code with `-fno-omit-frame-pointer` (`build.zig:40-43`). The alternatives are **DWARF/.eh_frame** (complete, slow, offline) and **ORC** (the kernel's own fast unwinder).
- sismo unwinds *live, in the kernel*, via `bpf_get_stack` — `BPF_F_USER_STACK` for the user half, no flag for the kernel half (`sched.bpf.c:282,315`) — turning byte counts into frame counts by dividing by eight.
- Kernel addresses never leave the kernel: **KASLR** would leak through them, so sismo resolves them in-kernel with `%pB`/**kallsyms** and **interns** each symbol to a small id (`resolve_ksym`, `sched.bpf.c:118`).
- User symbolization is deferred: `/proc/<pid>/maps` gives each PC its **module**, **build-id**, and **base_avma**; sismo stores the absolute address plus load base and lets an offline pass — trace_processor → **wholesym**, matched by build-id — append the names back into the trace (`perf_symbolize.zig`). **ASLR** is cancelled by `pc - base_avma`; build-id mismatches fail loudly, not silently.

You now hold a fully named call stack — a list of functions, deepest-last. The open question is what you *do* with thousands of them: how do identical stacks merge into the wide bars of a flame graph, and how does any of this become a queryable Perfetto trace?

[« Chapter 6 — ftrace and the scheduler timeline](06-ftrace-and-scheduling.md)  ·  [Chapter 8 — Flame graphs and the Perfetto trace »](08-flamegraphs-and-perfetto.md)
