---
spec_id: SLAB-04
title: Byte storage
crate: nexus-slab
status: Draft
version: 0.1.0
satisfies:
  - src/byte/mod.rs
  - src/byte/bounded.rs
  - src/byte/unbounded.rs
verified_by:
  - tests/allocator_tests.rs
  - tests/miri_tests.rs
  - src/byte/bounded.rs (unit tests)
  - src/byte/unbounded.rs (unit tests)
---

# SLAB-04 — Byte storage

**A byte slab can store different Rust types in equal-size slots as long as each value fits the same size and alignment limits.**

## Layer A: Language-agnostic contract

**Choose the slot by its storage dimensions and let the handle carry the type of the occupant.**

### 1. Purpose & scope

**Use byte storage for a mix of small native values or for byte payloads with a known maximum length.**

Typed operations preserve the identity and destruction rules of the stored type. Raw operations copy a byte range and leave its interpretation to the caller. Choose typed slabs for over-aligned values, which require a stricter address boundary than the byte profile supports. Use an explicit wire format when transferring data across a process or network. [SLAB-01](01-fixed-capacity-and-reservation.md) · [SLAB-02](02-chunk-growth-and-reservation.md)

### 2. Domain model & invariants

**Separate the usable byte count from the physical stride and alignment of the storage.**

#### 2.1 Definitions

**N is the configured payload limit for one slot.**

*Alignment* sets the address boundary on which a type can start. An 8-byte-aligned address is a multiple of eight. *Stride* is the address distance between consecutive cells. The actual storage for each cell may include padding beyond N so the next cell starts on its required boundary.

#### 2.2 Invariants

**A slot is free, reserved, occupied by one initialized typed value, or occupied by a raw byte payload.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| BYT-01 | Typed fit | A value of type T is allowed only if size(T) ≤ N and alignment(T) ≤ 8 bytes. Evaluate both conditions before writing. |
| BYT-02 | Raw fit | Copy L bytes only when 0 ≤ L ≤ N. The source must be valid to read for L bytes and its copied range must not overlap the destination range. Keep the initialized extent with the caller. |
| BYT-03 | Typed ownership | A typed occupant has one logical release obligation and the handle preserves the type. Typed `free` drops that type and typed `take` moves it out. |
| BYT-04 | Raw ownership | Return a raw slot exactly once to its origin. End every outstanding access and complete any cleanup owed for its contents before release. |
| BYT-05 | Layout | The payload and free-list link start at the cell base. Size and alignment checks apply to the configured payload even when the physical cell is larger due to padding or its link. |

```text
N = 8, on a target with 8-byte pointers and pointer alignment
Slot 0 occupied by u32   [4 bytes used by value][4 bytes outside its value]
Slot 1 occupied by u64   [8 bytes used by value                        ]
Either slot when free    [8-byte next-free link                         ]
```

### 3. Operations & state transitions

**Validate before writing and consume the claim or handle when the caller commits or releases the slot.**

| Req ID | Operation | Input and post-condition |
| --- | --- | --- |
| BYT-06 | Direct typed allocation | Validate fit before asking for a slot, even if the bounded slab is full. On valid input, reserve and initialize a slot or apply the slab's full or growth policy. |
| BYT-07 | Reserve and write | A claim holds storage, native byte address, and owning chunk index. A typed commit validates and initializes one value and returns a typed handle. Dropping an uncommitted claim returns the slot without dropping a value. |
| BYT-08 | Direct or claimed raw write | Check length against N, then copy L bytes into the slot and return its base pointer. On success, consume any claim. Only the copied byte range is promised initialized by this operation. |
| BYT-09 | Return a raw slot | Relink the exact base pointer to the owning slab or chunk without invoking a destructor. Supply the correct saved index to the indexed unbounded variant. A claim's `as_ptr` exposes the reservation while the claim still owns it. Do not separately free that pointer while a claim can return it. |
| BYT-10 | Return a typed slot | Enforce the handle kind, type, and origin rules. `free` calls the typed destructor, `take` transfers the value, and `free_pinned` drops in place. |

### 4. Acceptance criteria (Gherkin)

**Test type limits, mixed occupants, and exact raw copying through valid handles and pointers.**

```gherkin
Feature: Byte storage

  Scenario: Store two types in one slab (BYT-01, BYT-03, BYT-10)
    Given a bounded byte slab with two 8-byte slots
    When the caller stores 7 as a u32 and 42 as a u64
    Then each typed handle reads its original value
    And the caller can free both through the same issuing slab

  Scenario: Reject an invalid type before reporting full (BYT-01, BYT-06)
    Given a full bounded slab with an 8-byte payload limit
    When fallible typed allocation receives a 9-byte array
    Then the call panics for exceeding the payload limit
    And the original occupant remains present

  Scenario: Reject excessive alignment even when size fits (BYT-01)
    Given a byte slab with a 32-byte payload limit
    When allocation receives a value requiring 16-byte alignment
    Then allocation panics before reserving or writing a slot

  Scenario: Copy an exact raw payload (BYT-02, BYT-08, BYT-09)
    Given a claim in a growable byte slab with an 8-byte payload limit
    When the caller writes the raw bytes 10, 20, 30
    Then the first three destination bytes are 10, 20, 30
    And indexed raw release returns the slot using the claim's saved index
```

## Layer B: Rust target binding

**Use the byte module for the const-sized storage variants and their typed or raw access operations.**

### 1. Public signatures & attributes

**The const parameter N sets the payload limit, while each typed method independently selects its value type T.**

Use `nexus_slab::byte::{bounded, unbounded, ByteClaim, Slot, PinnedSlot}` and `nexus_slab::Full`. In the table, each byte slab receiver is parameterized as `Slab<const N: usize>`. The handle methods and traits are in [SLAB-03](03-handle-lifecycle-and-pinning.md).

| Receiver | Signature |
| --- | --- |
| Bounded | `pub unsafe fn with_capacity(capacity: usize) -> Self`, `pub fn capacity(&self) -> usize` |
| Bounded | `pub fn try_alloc<T>(&self, value: T) -> Result<Slot<T>, Full<T>>`, `pub fn try_claim(&self) -> Option<ByteClaim<'_>>` |
| Unbounded | `pub unsafe fn with_chunk_capacity(chunk_capacity: usize) -> Self` |
| Both | `pub fn alloc<T>(&self, value: T) -> Slot<T>`, `pub fn claim(&self) -> ByteClaim<'_>` |
| Both | `pub fn free<T>(&self, ptr: Slot<T>)`, `pub fn take<T>(&self, ptr: Slot<T>) -> T`, `pub fn free_pinned<T>(&self, ptr: PinnedSlot<T>)` |
| Both | `pub unsafe fn alloc_raw(&self, src: *const u8, size: usize) -> *mut u8`, `pub unsafe fn free_raw(&self, ptr: *mut u8)` |
| Unbounded | `pub unsafe fn free_raw_in_chunk(&self, ptr: *mut u8, chunk_idx: usize)` |
| `ByteClaim<'a>` | `pub fn write<T>(self, value: T) -> Slot<T>`, `pub unsafe fn write_raw(self, src: *const u8, size: usize) -> *mut u8` |
| `ByteClaim<'a>` | `pub fn as_ptr(&self) -> *mut u8`, `pub fn slot_size(&self) -> usize`, `pub fn chunk_idx(&self) -> usize` |
| `unbounded::Builder` | `pub fn new() -> Self`, `pub fn chunk_capacity(self, cap: usize) -> Self`, `pub fn initial_chunks(self, n: usize) -> Self`, `pub unsafe fn build<const N: usize>(self) -> Slab<N>` |

The unbounded byte builder implements `Clone`, `Default`, and `Debug`, and defaults to 256 slots per chunk and zero initial chunks. `ByteClaim` implements `Drop` and `Debug`, returns N from `slot_size`, and returns index zero in a bounded slab. The public backing type `AlignedBytes<N>` has `#[repr(C, align(8))]`, a private `[u8; N]` payload, and implements `Clone` and `Copy`.

```rust
use nexus_slab::byte::unbounded::Slab;

fn main() {
    // SAFETY: All raw access ends before this slab returns the slot.
    let slab = unsafe { Slab::<8>::with_chunk_capacity(1) };
    let payload = [10_u8, 20, 30];
    let claim = slab.claim();
    let chunk = claim.chunk_idx();
    // SAFETY: The source has three readable bytes and is separate from the slot.
    let ptr = unsafe { claim.write_raw(payload.as_ptr(), payload.len()) };
    // SAFETY: Exactly these three destination bytes were initialized above.
    let observed = unsafe { ptr.cast::<[u8; 3]>().read() };
    // SAFETY: The pointer is the live slot base and chunk is its saved index.
    unsafe { slab.free_raw_in_chunk(ptr, chunk) };
    assert_eq!(observed, payload);
}
```

### 2. Memory & performance guarantees

**Every slot reserves the same stride, while a raw write copies only its supplied byte count.**

Use the slot-cell formula from SLAB-03 with `AlignedBytes<N>` as the value type. For 8-byte pointers aligned to 8, the stride is max(8, round-up-to-8(N)). At N = 13, each slot spans 16 bytes and accepts at most 13 payload bytes. No stored type tag is required to drop or read a typed occupant because the handle supplies T. Check fit with constant-time size and alignment comparisons. Copying L raw bytes costs O(L). Bounded release and indexed unbounded raw release have O(1) bookkeeping. Ordinary unbounded release can scan all chunks. Claims remember the owning index, so abandonment also costs O(1) bookkeeping.

### 3. Compile-time vs. runtime boundary

**Rust fixes N per slab type, but the public byte operations check fit at runtime.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| BYT-01, BYT-06, BYT-07 | T exceeds N or alignment 8 | Runtime | Assertions panic before writing. Direct typed allocation checks before acquiring a slot. A claimed write that unwinds drops the claim and returns the reservation. |
| BYT-02, BYT-08 | Raw size exceeds N | Runtime | Length assertion panics. A direct write checks before reserving. |
| BYT-02, BYT-09 | Invalid pointer, overlapping bytes, wrong index, or repeated release | Unsafe caller contract | Provide live, correctly derived pointers and obey aliasing. Debug checks do not replace this contract. |
| BYT-06, BYT-07 | Valid request but bounded slab is full | Runtime | `try_alloc` returns the original value in `Full`, `try_claim` returns `None`, and their panicking forms panic. |
| BYT-10 | Typed cleanup | Compile time and runtime | The handle carries T, so `free` dispatches the correct destructor and `take` returns T. |
