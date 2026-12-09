---
spec_id: SLT-01
title: Construction and payload eligibility
crate: nexus-slot
status: Draft
version: 0.1.0
satisfies:
  - "src/lib.rs (Pod and built-in implementations)"
  - "src/spsc.rs (slot and initial state)"
  - "src/spmc.rs (shared_slot and initial state)"
verified_by:
  - "src/spsc.rs (read_before_write_returns_none)"
  - "src/spmc.rs (read_before_write_returns_none)"
  - tests/pod_compile_fail.rs
  - tests/miri_tests.rs
---

# SLT-01 — Construction and payload eligibility

**Create an empty slot with one writer and one reader, and admit only fixed-size payloads whose bytes can be copied safely.**

## Layer A: Language-agnostic contract

**Construct one shared payload cell and keep it unreadable until a writer publishes a complete value.**

### 1. Purpose & scope

**Use construction to fix a slot's payload type and reader topology for its lifetime.**

A slot is an in-process handoff for complete snapshots such as the current bid and ask. Choose the single-reader form (SPSC, single producer and single consumer) or the shared-reader form (SPMC, single producer and multiple consumers). Both begin with one reader. The shared-reader form permits that reader to be duplicated. [Reader topology and consumption](03-reader-topology-and-consumption.md)

### 2. Domain model & invariants

**Every byte in the payload belongs to the value, and all endpoints refer to the same cell.**

| Req ID | Rule | Invariant |
|---|---|---|
| SLOT-001 | Payload eligibility | The representation has a fixed byte size and alignment. Every bit pattern is a valid value, every byte is initialized in a supplied value, and the layout contains no padding bytes. Copying the representation must preserve validity without transferring unique ownership. No payload destructor is required. |
| SLOT-002 | Endpoint population | Construction creates exactly one writer and one reader over one cell. The shared-reader form permits creating more reader handles over that cell. |
| SLOT-003 | Empty state | The cell starts without a published payload. The initial writer sequence, shared sequence, and reader's last-seen sequence all equal 2. No reader copies the cell in this state. |
| SLOT-004 | In-process ownership | Endpoint creation assigns shared ownership of the cell. Each endpoint retains the allocation for as long as it is live. |

*Padding* is unused space a compiler inserts between fields or at the end of a value for memory alignment. The slot copies the entire byte range, so even a gap at the end violates SLOT-001. Zero-sized eligible values still have publications, because the sequence changes even when there are zero payload bytes.

### 3. Operations & state transitions

**Validate the payload type, initialize metadata, then return both endpoints together.**

| Operation | Input | Transition | Observable outcome |
|---|---|---|---|
| Create single-reader slot | Eligible type and single-reader topology | Allocate one cell and its shared sequence. Initialize both endpoints' local sequence state to 2. | Return one writer and one reader. The first read returns an empty result. |
| Create shared-reader slot | Eligible type and shared-reader topology | Perform the same initialization and mark the writer alive. | Return one writer and one duplicable reader. The first read returns an empty result. |
| Reject an ineligible payload | Type violates SLOT-001 | Reject or exclude the type before a slot can use its representation. | No valid slot can be constructed for that type. |

No capacity or initial payload is supplied. A new publication replaces the entire cell. [Publication and overwrite](02-publication-and-overwrite.md)

### 4. Acceptance criteria (Gherkin)

**Exercise both empty constructors and enforce payload eligibility before publishing.**

```gherkin
Feature: Construction and payload eligibility

  Scenario: Construct either slot initially empty (SLOT-002, SLOT-003)
    Given an eligible unsigned 64-bit integer payload
    When a single-reader slot or a shared-reader slot is constructed
    Then construction returns one writer and one reader
    And a read before the first write returns no value

  Scenario: Exclude padded payloads (SLOT-001)
    Given a fixed-size record with unused bytes between its fields
    When its representation is evaluated for use as a payload
    Then the record is ineligible

  Scenario: Publish an eligible zero-sized payload (SLOT-001, SLOT-003)
    Given an empty slot for a zero-sized eligible payload
    When the writer publishes that value
    Then one successful read is possible for that reader
    And a second read without another publication returns no value
```

## Layer B: Rust target binding

**Use the constructor for the reader count and satisfy the unsafe `Pod` contract before constructing a slot.**

### 1. Public signatures & attributes

**Both constructors accept a `Pod` type and return the two handles by value.**

| Location | Public declaration |
|---|---|
| `nexus_slot` | `pub unsafe trait Pod: Sized {}` |
| `nexus_slot::spsc` | `pub fn slot<T: Pod>() -> (Writer<T>, Reader<T>)` |
| `nexus_slot::spmc` | `pub fn shared_slot<T: Pod>() -> (Writer<T>, SharedReader<T>)` |
| Built-in implementations | `u8`, `u16`, `u32`, `u64`, `u128`, `usize`, `i8`, `i16`, `i32`, `i64`, `i128`, `isize`, `f32`, `f64`, and `[T; N]` for any `T: Pod` and `N: usize`. |
| Writer and reader handles | Implement `std::fmt::Debug` for `T: Pod` using their local sequence fields. Formatting requires no `Debug` implementation on `T` and does not inspect the shared payload. |

`Copy` alone does not prove `Pod`. For example, `bool` is `Copy` and has invalid bit patterns. When implementing `Pod` for a record, verify the layout on every supported target. `#[repr(C)]` fixes the layout algorithm but can still insert padding. The constructors separately reject any instantiation where `std::mem::needs_drop::<T>()` is true.

Run the example in a Cargo binary that uses the pinned crate revision. [Dependency setup](README.md#5-how-to-use-the-crate)

```rust
use nexus_slot::{Pod, spmc, spsc};

#[repr(C)]
struct Quote {
    bid: u64,
    ask: u64,
}

// SAFETY: Both u64 fields accept every bit pattern, have no destructor,
// and their identical size and alignment leave no gaps in this C layout.
unsafe impl Pod for Quote {}

fn main() {
    let (mut writer, mut reader) = spsc::slot::<Quote>();
    assert!(reader.read().is_none());
    writer.write(Quote { bid: 100, ask: 101 });
    let quote = reader.read().unwrap();
    assert_eq!((quote.bid, quote.ask), (100, 101));

    let (mut empty_writer, mut empty_reader) = spmc::shared_slot::<[u8; 0]>();
    assert_eq!(empty_reader.read(), None);
    empty_writer.write([]);
    assert_eq!(empty_reader.read(), Some([]));
    assert_eq!(empty_reader.read(), None);
}
```

### 2. Memory & performance guarantees

**Allocate one shared block at construction and one fixed-size handle per endpoint.**

- **Shared storage.** Store the sequence and `UnsafeCell<MaybeUninit<T>>` in an `Arc`. `MaybeUninit` lets the cell exist before there is a payload. `UnsafeCell` permits mutation through shared ownership, and the publication protocol coordinates access. SPMC adds one atomic writer-alive flag.
- **Handle storage.** The writer stores one local sequence and an `Arc` handle. The reader stores one last-seen sequence and an `Arc` handle. Cloned readers share the payload and add only handle storage.
- **Initialization work.** Construction explicitly initializes a constant number of metadata fields and leaves the payload uninitialized. The allocation must fit the payload, metadata, reference counts, and alignment padding. Exact sizes and cache-line placement are implementation- and target-dependent.
- **Allocation failure.** Construction uses the standard library's infallible `Arc::new` path and returns the pair directly. Allocation failure follows the process allocation-error behavior.
- **Platform.** This binding uses `std` and native pointer-sized and byte atomics. The shared in-memory representation has no public ABI or wire encoding.

### 3. Compile-time vs. runtime boundary

**Establish the payload obligations at compile time and initialize the shared lifetime at runtime.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| SLOT-001 | Type implements `Pod` | Compile time | The trait bound rejects a missing implementation. A custom unsafe implementation carries the representation proof. Rust does not inspect it for padding or invalid bit patterns. |
| SLOT-001 | Payload needs no destructor | Compile time | An inline constant assertion evaluated for the instantiated constructor enforces `!needs_drop::<T>()`. Its diagnostic contains `Pod types must not require drop`. |
| SLOT-002 | Select reader topology | Compile time | The constructor's return types determine whether the reader can be cloned. |
| SLOT-003 | Establish empty state | Runtime | Build an uninitialized payload and set the shared and local sequence fields to 2. |
| SLOT-004 | Establish shared ownership | Runtime | Allocate one `Arc` block and place one strong reference in each returned handle. |
