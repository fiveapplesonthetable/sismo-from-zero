# Chapter 12 — From sample to Perfetto packet

*Prerequisite: [Chapter 11 — The Linux CPU profiler II: the Zig loader](11-bpf-loader-zig.md). The loader's worker thread has just pulled a finished sample out of the ring buffer and interned its callstack into a per-sequence dictionary. This chapter delivers the last hop: how that in-memory sample becomes the exact bytes of a **TracePacket** on the wire — a hand-rolled **protobuf** encoder in Zig, the **interned-data** trick that keeps the trace small, and the thin C++ SDK shim that hands those bytes to the Perfetto service. The central term is the wire format; the central tension is that sismo encodes every byte itself and lets C++ touch none of it.*

All citations are against the sismo tree at `/home/zim/dev/sismo-test/sismo`; cite paths like `src/perfetto_proto.zig:336`. Line numbers are the anchor's neighborhood — the quoted symbol is the reliable handle.

---

## 12.1 Why encode protobuf by hand at all

[Chapter 8 — Flame graphs and the Perfetto trace](08-flamegraphs-and-perfetto.md) settled *why* sismo emits Perfetto: it inherits a mature UI, a SQL engine, and a stable schema instead of inventing a viewer. A Perfetto trace is a length-delimited stream of **TracePacket** messages, each one a protobuf. So the question this chapter answers is mechanical: given a sample sitting in memory — cpu, tid, a counter reading, a callstack id — how do those fields turn into the byte sequence a `.pftrace` file is made of?

The obvious design is to reach for the official tooling. Perfetto ships `.proto` schemas; `protoc` generates C++ classes; the Tracing SDK has typed builders (`packet->set_timestamp(...)`, `packet->mutable_perf_sample()`). Why not just call those?

Three things push against it:

1. **The encoders live on the wrong side of the language boundary.** sismo's orchestration is Zig (Chapters 9–11); the SDK builders are C++. Routing every field of every sample across an FFI boundary — one call per `set_*` — is a lot of glue, and the glue would carry domain knowledge ("a perf sample has a cpu and a tid"), which is exactly the knowledge you don't want duplicated in a second language.
2. **sismo emits fields the upstream proto doesn't have.** The cache focus (Chapter 4) attaches a **data linear address** and a resolved memory-region label to each sample — `data_address` and `data_symbol`, sismo extensions to `PerfSample`. A generated upstream builder simply has no setter for a field that isn't in upstream's schema.
3. **The protobuf wire format is genuinely small.** It is four wire types and a tag byte. Encoding the handful of message shapes sismo emits is less code than the FFI shim to drive someone else's encoder would be.

So sismo encodes protobuf itself, in Zig, and the C++ side becomes glue that never looks inside the bytes. The module header says it without apology:

```zig
// src/perfetto_proto.zig:4
//! Hand-rolled byte builders for the Perfetto proto messages sismo
//! emits. The C++ side is glue only — every byte that goes on the wire
//! is built here in Zig.
```

> **The one rule of this chapter:** every byte on the wire is built in Zig. C++ parses descriptors and configs (it has to — they go *into* the SDK), but it never *constructs* a payload. If you find yourself wanting to set a proto field in C++, you're in the wrong file.

The litmus test for this chapter: by the end, the [protobuf encoding guide](https://protobuf.dev/programming-guides/encoding/) should read like a description of code you've already seen, and the `perf_sample` row you query in `trace_processor` should be traceable back to the exact `try w.writeUint32(...)` that produced its bytes.

---

## 12.2 The wire format is four cases

Before any Perfetto-specific message, you need the primitive that all of them are built from. The protobuf wire format encodes a message as a flat sequence of `(tag, value)` pairs. The **tag** packs two things into one varint: the **field number** (the integer the schema assigns each field) and a 3-bit **wire type** that says how to read the value that follows.

```
tag = (field_number << 3) | wire_type
```

There are only a handful of wire types, and sismo uses four:

| Wire type | Number | Carries | sismo writer |
|---|---|---|---|
| **VARINT** | 0 | `uint*`, `int*`, `bool`, `enum` | `writeUint64`/`writeBool`/`writeEnum` |
| I64 | 1 | 8-byte fixed | (unused) |
| **LEN** | 2 | string, bytes, **sub-message** | `writeString`/`writeMessage` |
| I32 | 5 | 4-byte fixed | (unused) |

The whole encoder is one struct wrapping a growable byte buffer. Everything else is built on a single primitive — the **varint**, a little-endian base-128 encoding where the top bit of each byte means "more bytes follow":

```zig
// src/proto_writer.zig:45
fn writeVarint(self: *ProtoWriter, v: u64) !void {
    var x = v;
    while (x >= 0x80) {
        try self.buf.append(self.gpa, @intCast((x & 0x7f) | 0x80));
        x >>= 7;
    }
    try self.buf.append(self.gpa, @intCast(x & 0x7f));
}
```

Read it directly: while the value still has more than 7 significant bits, emit the low 7 bits with the continuation bit (`0x80`) set and shift right; when 7 bits are left, emit them with the continuation bit clear. The number 150 becomes `0x96 0x01` — and the module's test asserts exactly that, which is the cheapest possible proof the encoder is correct:

```zig
// src/proto_writer.zig:103
test "varint roundtrip" {
    var w: ProtoWriter = .init(std.testing.allocator);
    defer w.deinit();
    try w.writeUint64(1, 150);
    // tag = 1<<3|0 = 0x08; varint(150) = 0x96 0x01
    try std.testing.expectEqualSlices(u8, &.{ 0x08, 0x96, 0x01 }, w.bytes());
}
```

The tag writer is the formula above, verbatim — field number shifted up three bits, wire type OR'd into the bottom:

```zig
// src/proto_writer.zig:54
fn writeTag(self: *ProtoWriter, field: u32, wire: u3) !void {
    try self.writeVarint((@as(u64, field) << 3) | wire);
}
```

The `wire: u3` is Zig pulling its weight at the type level: a wire type is *exactly* three bits, and the type says so, so an out-of-range wire type is a compile error, not a corrupt tag. Every typed writer is then a two-liner — tag, then value:

```zig
// src/proto_writer.zig:58
pub fn writeUint64(self: *ProtoWriter, field: u32, value: u64) !void {
    try self.writeTag(field, 0);
    try self.writeVarint(value);
}
```

### Signed integers: width is load-bearing

There's one subtlety worth slowing down on, because it's a place hand-rolled encoders go wrong. Protobuf's `int32`/`int64` are *not* zigzag-encoded — that's `sint32`/`sint64`. A plain `int32` is the value's two's-complement bit pattern, widened to a varint. A negative `int32` therefore encodes as a full 5-byte varint (its sign bits run all the way up), and a negative `int64` as 10 bytes. sismo keeps the two distinct and reinterprets the bits with `@bitCast` rather than converting the value:

```zig
// src/proto_writer.zig:76
pub fn writeInt32(self: *ProtoWriter, field: u32, value: i32) !void {
    try self.writeUint32(field, @bitCast(value));
}
```

`@bitCast(value)` reinterprets the `i32`'s bits as a `u32` — same 32 bits, no sign extension, no arithmetic. Feeding `-1` through it yields `0xFFFFFFFF`, which the varint writer turns into the 5-byte form the schema expects. Had this used `@intCast` (a value conversion) it would have failed to compile, because `-1` is not representable as a `u32` — the cast zoo from Chapter 11 is doing semantic work here, not ceremony.

### Nesting: a sub-message is just length-prefixed bytes

The last writer is the one that makes the whole format compose. A nested message — a `PerfSample` inside a `TracePacket`, say — is encoded as a LEN field: tag, then the length, then the sub-message's already-encoded bytes.

```zig
// src/proto_writer.zig:96
pub fn writeMessage(self: *ProtoWriter, field: u32, msg: []const u8) !void {
    try self.writeTag(field, 2);
    try self.writeVarint(msg.len);
    try self.buf.appendSlice(self.gpa, msg);
}
```

This is the move the whole module is organized around, and the file header names it: encode the sub-message into its *own* `ProtoWriter`, then hand its `bytes()` to `writeMessage` on the parent, which prepends the length prefix. A message is a buffer; a field that is a message is that buffer's bytes, length-tagged. Encoders nest by nesting `ProtoWriter`s — which is why every encoder in the next section follows the same shape: build a child, pass `child.bytes()` up.

That is the entire wire format. Ninety lines of `proto_writer.zig`, and you can now encode any Perfetto message by knowing only its field numbers.

---

## 12.3 A message is a struct with defaults

Now lift one level. `perfetto_proto.zig` turns the byte primitives into the specific messages sismo emits. The pattern repeats: a Zig `struct` describes the message's fields (with Zig defaults standing in for proto defaults), and a paired `encode*` function walks the struct into a `ProtoWriter`. Here is `PerfSample` — the message that carries one stack sample:

```zig
// src/perfetto_proto.zig:316
pub const PerfSample = struct {
    cpu: u32,
    pid: u32,
    tid: u32,
    callstack_iid: u64 = 0,
    timebase_count: u64 = 0,
    follower_counts: []const u64 = &.{},
    data_address: u64 = 0,
    data_symbol: ?[]const u8 = null,
};
```

The defaults aren't cosmetic — they encode a wire-level convention. In proto3, a field equal to its default is *absent* from the wire; a reader that doesn't see field 4 (`callstack_iid`) infers the default (0, meaning "no callstack"). So the encoder's job is to **omit fields that are at their default** — the **omit-if-zero** pattern — and the struct defaults are the spec for what "default" means per field:

```zig
// src/perfetto_proto.zig:336
pub fn encodePerfSample(gpa: std.mem.Allocator, s: PerfSample) ![]u8 {
    var w = ProtoWriter.init(gpa);
    errdefer w.deinit();
    try w.writeUint32(1, s.cpu);
    try w.writeUint32(2, s.pid);
    try w.writeUint32(3, s.tid);
    if (s.callstack_iid != 0) try w.writeUint64(4, s.callstack_iid);
    if (s.timebase_count != 0) try w.writeUint64(6, s.timebase_count);
    for (s.follower_counts) |fc| try w.writeUint64(7, fc);
    if (s.data_address != 0) try w.writeUint64(20, s.data_address);
    if (s.data_symbol) |sym| try w.writeString(21, sym);
    return w.buf.toOwnedSlice(gpa);
}
```

Read it field by field. `cpu` (1), `pid` (2), `tid` (3) are written unconditionally — they're meaningful at zero (CPU 0 is a real CPU). `callstack_iid` (4) and `timebase_count` (6) are written only when non-zero — `if (s.callstack_iid != 0)`. The `follower_counts` (7) are a *repeated* field: a `for` loop writes the same tag once per element, which is exactly how protobuf encodes `repeated` — no count, no wrapper, just the tag appearing N times. And the two sismo extensions appear last: `data_address` (20) as a varint, `data_symbol` (21) as a string, each guarded. An optional Zig field maps cleanly onto the wire convention: `data_symbol: ?[]const u8`, and `if (s.data_symbol) |sym|` unwraps-and-writes only when present.

The comment above the function is careful to mark which field numbers are upstream and which are sismo's, because that line is exactly where the fork diverges from `google/perfetto`:

```zig
// src/perfetto_proto.zig:339
// ... cpu = 1, pid = 2, tid = 3, callstack_iid = 4, timebase_count
// = 6, follower_counts = 7 — matches profiling/profile_packet.proto. The
// data_address (20) / data_symbol (21) fields are a sismo extension ...
```

> **For wire formats, read the comment as `fieldname (field number) = value`.** Field 1 is `cpu`, field 20 is `data_address`. The numbers are the contract with `trace_processor`; the names are for you.

### The TracePacket envelope

A `PerfSample` never travels alone — it rides inside a `TracePacket`, the universal envelope. The envelope carries a timestamp, sequence flags (Section 12.4), and exactly one payload field whose number selects the payload type (66 = `perf_sample`). sismo builds the envelope body with a small helper that takes the payload's field number and bytes:

```zig
// src/perfetto_proto.zig:276
pub fn encodeTracePacketBody(
    gpa: std.mem.Allocator,
    timestamp_ns: u64,
    sequence_flags: u32,
    payload_field_tag: u32,
    payload_bytes: []const u8,
) ![]u8 {
    var w = ProtoWriter.init(gpa);
    errdefer w.deinit();
    if (timestamp_ns != 0) try w.writeUint64(TP_FIELD_TIMESTAMP, timestamp_ns);
    if (sequence_flags != 0) try w.writeUint32(TP_FIELD_SEQUENCE_FLAGS, sequence_flags);
    try w.writeMessage(payload_field_tag, payload_bytes);
    return w.buf.toOwnedSlice(gpa);
}
```

Same shape as everything else: omit-if-zero on timestamp and flags, then `writeMessage` to nest the payload. The constants `TP_FIELD_TIMESTAMP = 8` and `TP_FIELD_SEQUENCE_FLAGS = 13` (`perfetto_proto.zig:268`) name the envelope's field numbers so the call sites read as English. The `.{ ... }` options idiom — a struct literal with named fields and defaults — is how every one of these encoders is called: you name only the fields that differ from default, and the rest fall to their zero values, which the encoder then omits.

---

## 12.4 Interning: say "[kernel.kallsyms]" once

Here is the naïve design, and why it would sink the trace. Every CPU sample carries a callstack — a list of frames, each frame in some mapping, each mapping with a path like `/usr/lib/x86_64-linux-gnu/libc.so.6` and possibly a build-id. At 1000 Hz over 30 seconds that's tens of thousands of samples, and the *same* mapping path, the *same* kernel symbol name, the *same* frame reappear in nearly every one. Writing the full strings into every packet would produce a trace that is mostly the bytes of `libc.so.6` repeated thirty thousand times.

The fix is **interning**: assign each distinct string/mapping/frame/callstack a small integer **iid** (interned id), emit the full definition *once*, and from then on refer to it by iid. Perfetto's trace model has first-class support for this — an `InternedData` block carries the definitions, and a per-sequence flag tells `trace_processor` how to manage the dictionary.

That flag is the mechanism that makes iids safe. A trace is a multiplexed stream of packets from several producer sequences; an iid only means something *relative to its sequence's* dictionary. Two `sequence_flags` values coordinate it:

```zig
// src/perfetto_proto.zig:312
pub const SEQ_INCREMENTAL_STATE_CLEARED: u32 = 1;
pub const SEQ_NEEDS_INCREMENTAL_STATE: u32 = 2;
```

`SEQ_INCREMENTAL_STATE_CLEARED` (1) marks the *first* packet of a fresh sequence: it tells `trace_processor` to throw away any interning state and start the dictionary over at iid 1. `SEQ_NEEDS_INCREMENTAL_STATE` (2) marks every sample packet: it tells `trace_processor` "this packet's iids are only resolvable against the accumulated dictionary — don't reorder me ahead of the definitions I depend on." Get this wrong and the UI shows frames named `iid 47` because it resolved a reference before seeing its definition.

The loader from Chapter 11 drives both flags. On the first sample of a new session it resets its own interning state (so its counters restart in lockstep with `trace_processor`'s) and emits the defaults packet flagged CLEARED:

```zig
// src/linux_bpf_capture.zig:651
if (self.need_defaults.swap(false, .acq_rel)) {
    self.interner.reset(self.gpa);
    self.emitDefaults();
}
self.emitSample(rec);
```

`emitDefaults` writes a `PerfSampleDefaults` (the timebase and follower counter *names*, interned once for the sequence) wrapped in a `TracePacketDefaults`, in a `TracePacket` flagged `SEQ_INCREMENTAL_STATE_CLEARED` (`linux_bpf_capture.zig:706`). Every later sample inherits those defaults — it never re-states the counter names.

### Where the definitions ride

The `Interner` (Chapter 11) is six hash maps — paths, build-ids, function names, mappings, frames, callstacks — each mapping a key to its iid, with a `next_*` counter handing out fresh iids (`linux_bpf_capture.zig:320`). Interning a string is one `getOrPut`: on a hit, return the existing iid for free; on a miss, allocate the next iid *and* emit the definition into an `InternedData` writer that will ride along in this very packet:

```zig
// src/linux_bpf_capture.zig:916
const gop = try map.getOrPut(self.gpa, bytes);
if (gop.found_existing) return gop.value_ptr.*;
gop.key_ptr.* = try self.gpa.dupe(u8, bytes);
const iid = next.*;
next.* += 1;
gop.value_ptr.* = iid;
var s = ProtoWriter.init(self.gpa);
defer s.deinit();
try s.writeUint64(1, iid);          // InternedString.iid = 1
try s.writeString(2, bytes);        // InternedString.str = 2
try idw.writeMessage(field, s.bytes());
```

That `idw` (the InternedData writer) accumulates *only the newly-seen* entries for this sample — the first sample pays for `libc.so.6`, every subsequent sample that touches it pays nothing. A mapping definition nests further: it interns its path string and build-id first (getting their iids), then writes a `Mapping` referencing them by iid (`linux_bpf_capture.zig:961`). The synthetic kernel mapping — named `[kernel.kallsyms]` so `trace_processor` classifies its frames as kernel — is interned exactly once per sequence, keyed by a sentinel start address of 0 (`linux_bpf_capture.zig:985`).

The sample packet then stitches the two together: the `InternedData` block (field 12) carrying any new definitions, and the `PerfSample` (field 66) referencing them by iid:

```zig
// src/linux_bpf_capture.zig:763
var tp = ProtoWriter.init(gpa);
defer tp.deinit();
tp.writeUint64(8, hdr.ts) catch return;
tp.writeUint32(13, perfetto_proto.SEQ_NEEDS_INCREMENTAL_STATE) catch return;
if (idw.bytes().len > 0) tp.writeMessage(12, idw.bytes()) catch return;
tp.writeMessage(perfetto_proto.TP_FIELD_PERF_SAMPLE, ps) catch return;
const body = tp.bytes();
perfetto.sismo_ds_emit(self.ds_slot, body.ptr, body.len);
```

Note the `if (idw.bytes().len > 0)` — the InternedData field is itself omit-if-empty. A sample whose every frame was already interned ships *just* its timestamp, flag, and a `PerfSample` of a few iids: a handful of bytes for a full stack. That is the entire payoff of interning, visible in one guard.

---

## 12.5 The handoff: Zig bytes through the C++ SDK

The bytes are built. Someone has to give them to the Perfetto service, which lives behind the C++ Tracing SDK. This is the only place C++ enters the encoding story — and it enters as a pipe, not a participant.

`sismo_ds_emit` is that pipe. The Zig side calls it with a slot number and the raw packet bytes; the C++ side opens a `TracePacket` on the SDK and pours the bytes in unchanged:

```cpp
// src/c/perfetto_ds.cc:204
case N:
    SismoSlot<N>::Trace([&](typename SismoSlot<N>::TraceContext ctx) {
        auto packet = ctx.NewTracePacket();
        packet->AppendRawProtoBytes(packet_bytes, packet_len);
    });
    break;
```

`AppendRawProtoBytes` is the load-bearing call: it appends the bytes verbatim into the packet the SDK is assembling, no parse, no re-encode. The C++ never learns that those bytes are a `PerfSample`; it sees an opaque blob and a length. That is the one rule from Section 12.1, made concrete — *all* the field tags, the varints, the interned ids were chosen in Zig, and C++ is a `memcpy` with a length prefix.

Why `Trace([&]{...})` and not a plain function call? Because `SismoSlot<N>::Trace` only invokes the lambda when *this* data source is active in *some* session — on an un-enabled slot it's a cheap no-op (`perfetto_ds.cc:201`). The loader can call `sismo_ds_emit` unconditionally; the SDK gates it.

### Why slots exist

The `SismoSlot<N>` machinery is worth a paragraph because it explains the `kMaxSlots = 8` you'll see in the file. The SDK's `DataSource<T>` keys its static state *by the type `T`* — so each distinct data source needs a distinct type. sismo doesn't know its data sources at compile time as named types (they're chosen at runtime: track_event, sched, cpu, heap, …), so it pre-bakes eight numbered types `SismoSlot<0>`..`SismoSlot<7>` and hands one out per registration:

```cpp
// src/c/perfetto_ds.cc:69
template <int Slot>
class SismoSlot : public perfetto::DataSource<SismoSlot<Slot>> {
   ...
    void OnSetup(const typename Base::SetupArgs& args) override {
        auto& cb = g_bundles[Slot];
        if (!cb.on_setup) return;
        std::string s = args.config->SerializeAsString();
        cb.on_setup(cb.user_arg, s.data(), s.size());
    }
```

Every slot method is mechanical: look up `g_bundles[Slot]` — a struct of Zig function pointers registered by `sismo_ds_register` — and forward. Even the lifecycle callbacks (`OnSetup`/`OnStart`/`OnStop`/`OnFlush`) carry no logic; the file's own comment is blunt about it: *"No data-source-specific logic in C++. All proto encoding (descriptor, per-DS config, payloads, VmProgram) lives in Zig"* (`perfetto_ds.cc:20`). Even when C++ touches a config, it does the minimum and bounces it back to Zig as bytes — `OnSetup` re-serializes the parsed `DataSourceConfig` to a string and hands it to the Zig callback to scan for sismo's vendor field. C++ parsed it only because the SDK delivered it parsed; it re-flattens it so the decision stays in Zig.

### The data path, end to end

Putting Sections 12.2–12.5 together as bytes moving through threads and processes:

```
  WORKER THREAD (linux_bpf_capture.zig)         IN-PROCESS C++ SDK            PERFETTO SERVICE
  ─────────────────────────────────────         ──────────────────           ────────────────
                                                                              (sismo_traced.cc,
   ring sample ─► internCallstack()                                            worker thread)
        │            └─ getOrPut → iids                                              │
        ▼               + InternedData bytes (idw)                                   │
   encodePerfSample(.{cpu,tid,iid,…})  ──┐                                           │
        │   proto_writer: tags+varints   │                                           │
        ▼                                │                                           ▼
   TracePacket body bytes ──────────────►│  sismo_ds_emit(slot, ptr, len)     ┌─────────────┐
   { ts(8), flags(13),                   │       │                            │  central    │
     interned_data(12)?,                 │       ▼                            │  trace      │
     perf_sample(66) }                   │  SismoSlot<N>::Trace(ctx):         │  buffer     │
                                         │   NewTracePacket()                 │  (V2)       │
                                         │   .AppendRawProtoBytes(ptr,len) ──►│  shared mem │
                                         └───────────────────────────────────┴──────┬──────┘
                                                                                     │ consumer
                                                                                     ▼ session
                                                                              ./sismo.pftrace
```

The consumer half closes the loop: `sismo_consumer.cc` opens a `TracingSession` against the same in-process backend, hands it the Zig-built `TraceConfig` (Section 12.3 builds these too, via `encodeTraceConfig`), and on `StopBlocking` the service drains its central buffer to the `.pftrace` file (`sismo_consumer.cc:60`). Every packet in that file is bytes that were assembled in Zig and never re-touched.

---

## 12.6 What lands in trace_processor

The reason all of this is worth the discipline is the other end. When `trace_processor` ingests the `.pftrace`, each `PerfSample` packet becomes one row in the **perf_sample** table; the interned mappings/frames/callstacks populate `stack_profile_mapping` / `stack_profile_frame` / `stack_profile_callsite`; and sismo's two extension fields surface as columns — most visibly `perf_sample.data_symbol`, the memory-region label a cache-miss sample touched. The field numbers you read off in Section 12.3 are precisely the contract that makes that ingestion deterministic: field 66 of a TracePacket *is* a perf sample, field 4 of a PerfSample *is* a callstack iid, and `trace_processor` knows it because the fork's schema says so.

That closes the producing side of sismo. A PMU counter overflowed (Chapters 2–3), an eBPF program captured a stack (Chapters 5, 10), the loader interned it (Chapter 11), and this chapter turned it into the exact bytes of a `perf_sample` row. The flame graph in [Chapter 8](08-flamegraphs-and-perfetto.md) is now a SQL query away.

---

## 12.7 What you now know

- The **protobuf** wire format is four wire types and a packed **tag** (`field_number << 3 | wire_type`); sismo's `ProtoWriter` (`proto_writer.zig`) implements it in ~90 lines, all built on the **varint**.
- **Nested messages** are length-prefixed bytes — encode a child into its own writer, hand its `bytes()` to the parent's `writeMessage`. Every encoder composes this way.
- proto3's absent-equals-default convention becomes the **omit-if-zero** pattern: a message is a Zig **struct with default fields**, and the encoder writes a field only when it differs from its default — Zig **optionals** (`?[]const u8`) and the `if (x != 0)` guard map straight onto the wire.
- `int32`/`int64` are two's-complement varints (not zigzag); `@bitCast` reinterprets `i32`↔`u32` bits so a negative value keeps its width.
- **Interning** assigns each distinct string/mapping/frame/callstack an **iid**, emits the definition once into an **InternedData** block, and references it thereafter — keeping a 30,000-sample trace small. The `SEQ_INCREMENTAL_STATE_CLEARED` / `SEQ_NEEDS_INCREMENTAL_STATE` **sequence_flags** coordinate the per-sequence dictionary with `trace_processor`.
- The C++ SDK is glue: `sismo_ds_emit` → `SismoSlot<N>::Trace` → `AppendRawProtoBytes` pours Zig-built bytes into a `TracePacket` verbatim. **Every byte on the wire is built in Zig**; C++ never constructs a payload.
- The result is rows in `trace_processor`'s **perf_sample** table (plus the `data_symbol` extension column), queryable as SQL and renderable as a flame graph.

The CPU path is now complete from counter to packet — but sismo records two other timelines (scheduling and heap) and runs on a second OS. The next chapter answers: how does one data flow serve two backends, and how does `comptime` pick between them?

[« Chapter 11 — The Linux CPU profiler II: the Zig loader](11-bpf-loader-zig.md)  ·  [Chapter 13 — Scheduling and the cross-platform mirror »](13-cross-platform.md)
