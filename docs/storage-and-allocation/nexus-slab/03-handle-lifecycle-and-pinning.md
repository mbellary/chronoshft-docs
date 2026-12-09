---
spec_id: SLAB-03
title: Handle lifecycle and pinning
crate: nexus-slab
status: Draft
version: 0.1.0
satisfies:
  - src/shared.rs
  - src/bounded.rs
  - src/unbounded.rs
  - src/byte/mod.rs
  - src/byte/bounded.rs
  - src/byte/unbounded.rs
verified_by:
  - tests/allocator_tests.rs
  - tests/miri_tests.rs
  - src/shared.rs (doctests)
  - src/byte/unbounded.rs (unit tests)
---

# SLAB-03 — Handle lifecycle and pinning

**A slot handle gives access to an occupied slot until the issuing slab consumes the handle and returns the storage to its free list.**

## Layer A: Language-agnostic contract

**Separate access to a stored value from responsibility for returning its storage.**

### 1. Purpose & scope

**Use this contract for manual lifetime management of typed values in both typed and byte slabs.**

Pinning is a promise that an occupant which depends on its address stays there through cleanup. Use it for values such as a future, a paused computation that may keep references into itself. Use a regular owning value when automatic cleanup at scope exit is required. Shared ownership has its own lifecycle. [SLAB-04](04-byte-storage.md) · [SLAB-05](05-reference-counted-ownership.md)

### 2. Domain model & invariants

**A slot belongs to one slab and its handle is valid only for the current occupant.**

#### 2.1 Definitions

**A raw pointer is an address that carries access rights but requires the caller to uphold validity and aliasing rules.**

*Aliasing* means reaching the same bytes through more than one reference or pointer. Shared references can read while no exclusive reference is active. Exclusive references permit mutation only when other conflicting access is absent. A *destructor* runs cleanup when a value is dropped.

#### 2.2 Invariants

**The caller upholds the issuing slab, lifetime, thread, and access rules from construction through release.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| HND-01 | One release obligation | Normal allocation issues one move-only handle. Releasing it consumes the handle. Any raw representation carries the same obligation. |
| HND-02 | Lifetime and origin | Keep the slab alive for all handles, references and usable raw pointers. Return a slot only to its issuing slab and exactly once. A reused address denotes a new occupant. |
| HND-03 | Access | An initialized plain slot supports shared read and exclusive mutable access for the lifetime of the borrow. Preserve native pointer access rights from the original allocation when deriving pointers. |
| HND-04 | Pinning | A pinned value stays at its address until its destructor runs there. Do not move out, replace, or recover a plain movable handle to a pinned occupant. |
| HND-05 | Thread ownership | Only one thread operates a slab's free lists. Usable slot handles and raw access derived from them stay with their creating thread. Drain slots and end borrows before transferring ownership of a movable slab. |

### 3. Operations & state transitions

**Choose whether to move out the value, destroy it in place, or transfer the handle to a raw pointer.**

| Req ID | Operation | Input and post-condition |
| --- | --- | --- |
| HND-06 | Obtain a raw pointer | Reading the pointer leaves the handle intact. Consuming the handle into a raw pointer transfers the release obligation, preserves the occupied state, and suppresses the handle's debug drop check. |
| HND-07 | Recover or alias a handle | Recover exactly one handle of the same kind and type from its live raw token. Unsafe plain pointer cloning creates an additional alias without reference counting. Coordinate exclusive access and discharge all aliases before recycling the slot exactly once. |
| HND-08 | Take a value | Consume a plain handle, move the value out without calling its destructor, return storage to the free list, and return the value to the caller. |
| HND-09 | Free a value | Consume a plain handle, run its destructor at the slot address, then return storage to the free list. |
| HND-10 | Pin and free | Consume a plain handle and issue a pinned handle for the same occupant. Provide shared and pinned mutable access. Consume that handle in pinned release, run the destructor at the original address, then return storage. |
| HND-11 | Tear down | Release all live values and finish using all derived pointers before slab destruction. Slab destruction releases backing memory without walking live values to run their destructors. Deliberately retaining backing storage forever can preserve a pinned value's address if release is impossible. |

```text
Plain handle -> take  -> caller owns value, slot is vacant
Plain handle -> free  -> value drops in place, slot is vacant
Plain handle -> pinned handle -> free_pinned -> drops in place, slot is vacant
```

A destructor that panics before returning can interrupt a release before the slot is reinserted. The API provides no recovery handle for that slot. Keep cleanup paths non-panicking when predictable reuse or pinned teardown is required.

### 4. Acceptance criteria (Gherkin)

**Check lifecycle transitions without executing invalid pointer access or violating the pinning promise.**

```gherkin
Feature: Handle lifecycle and pinning

  Scenario: Take transfers the value without running cleanup (HND-08)
    Given a slot holding a value whose destructor increments a counter
    When the issuing slab takes the value
    Then the counter is still zero and the slot can be allocated again
    When the caller drops the returned value
    Then the counter is one

  Scenario: Pinned cleanup runs at the original address (HND-04, HND-10)
    Given a pinned value that records its own address
    When the issuing slab frees the pinned handle
    Then the destructor observes the recorded address exactly once

  Scenario: Recover a raw handle exactly once (HND-01, HND-06, HND-07)
    Given an occupied typed slot
    When its handle is converted into a raw pointer and validly reconstructed
    Then the reconstructed handle reads the original value
    And the issuing slab can release it once

  Scenario: Reject moving a pinned value out through the handle (HND-04, HND-10)
    Given a Rust test that passes a PinnedSlot to Slab::take
    When it is compiled
    Then the call fails type checking
```

## Layer B: Rust target binding

**Typed handles carry a slot-cell pointer, and byte handles carry a byte pointer with a Rust type marker.**

### 1. Public signatures & attributes

**Plain and pinned operations use separate types so a pinned handle cannot be passed to `take`.**

Import the typed forms `Slot<T>`, `PinnedSlot<T>`, and `SlotCell<T>` from `nexus_slab`. Import the distinct byte handle forms from `nexus_slab::byte`. Set P to `*mut SlotCell<T>` for typed handles and to `*mut u8` for byte handles in the table.

| Receiver | Signature and trait binding |
| --- | --- |
| `Slot<T>` | `pub fn as_ptr(&self) -> P`, `pub fn into_raw(self) -> P`, `pub unsafe fn from_raw(ptr: P) -> Self`, `pub unsafe fn clone_ptr(&self) -> Self` |
| `Slot<T>` | `pub fn into_pinned(self) -> PinnedSlot<T>`. Implements `Deref<Target = T>`, `DerefMut`, `AsRef<T>`, `AsMut<T>`, `Borrow<T>`, and `BorrowMut<T>`. |
| `PinnedSlot<T>` | `pub fn as_ref(&self) -> Pin<&T>`, `pub fn as_mut(&mut self) -> Pin<&mut T>`. Implements `Deref<Target = T>` and `Borrow<T>`. |
| `PinnedSlot<T>` | `pub fn as_ptr(&self) -> P`, `pub fn into_raw(self) -> P`, `pub unsafe fn from_raw(ptr: P) -> Self` |
| Typed `bounded::Slab<T>`, `unbounded::Slab<T>` | `pub fn free(&self, slot: Slot<T>)`, `pub fn take(&self, slot: Slot<T>) -> T`, `pub fn free_pinned(&self, slot: PinnedSlot<T>)` |
| `SlotCell<T>` | `pub unsafe fn value_ref(&self) -> &T`, `pub unsafe fn value_mut(&mut self) -> &mut T`, `pub unsafe fn value_ptr(&self) -> *const T`, `pub unsafe fn value_ptr_mut(ptr: *mut SlotCell<T>) -> *mut T` |

`SlotCell<T>` is a `#[repr(C)]` union with an overlaid free pointer and `ManuallyDrop<MaybeUninit<T>>` storage. Both typed handle forms are `#[repr(transparent)]` over a slot pointer. The byte equivalents have Rust's default representation. Plain and pinned handles implement `Debug` when `T: Debug`. `SlotCell` accessors require a live occupant, appropriate read or write provenance, and exclusive access for mutation. Derive a writable pointer from the original raw slot pointer, without passing it through a shared reference.

```rust
use nexus_slab::bounded::Slab;
use std::marker::PhantomPinned;

struct Task {
    id: u64,
    _pin: PhantomPinned,
}

fn main() {
    // SAFETY: The pinned value is freed in place before the slab drops.
    let slab = unsafe { Slab::with_capacity(1) };
    let task = slab.alloc(Task { id: 42, _pin: PhantomPinned }).into_pinned();
    let id = task.as_ref().get_ref().id;
    slab.free_pinned(task);
    assert_eq!(id, 42);
}
```

### 2. Memory & performance guarantees

**A typed handle occupies one pointer and a slot overlays its list link with the value storage.**

Let A be the larger of the pointer and value alignment, and S the larger of their sizes. The cell alignment is A and the cell stride is S rounded up to a multiple of A. On a target with 8-byte pointers and 8-byte pointer alignment, a zero-sized value still consumes an 8-byte cell. Pinning, projection to a borrow, and conversion to and from a raw handle have O(1) bookkeeping with no heap allocation. Returning the slot costs O(1) for bounded storage and O(number of chunks) for the ordinary growable release path. Disposing of backing memory and debug scans at teardown are separate from release costs.

### 3. Compile-time vs. runtime boundary

**Handle types restrict ordinary Rust use while the unsafe constructor makes the caller responsible for lifetime and origin.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| HND-01, HND-08 | Use after consuming a handle | Compile time | Plain and pinned handles implement neither `Copy` nor `Clone`. Release consumes the handle. |
| HND-02, HND-07 | Slab is still live and matches the allocation | Caller at runtime | Handle types have no lifetime tied to the slab. Unsafe construction and raw operations rely on caller discipline. A debug address check is diagnostic only. |
| HND-04 | Safe movement of a pinned `!Unpin` occupant | Compile time and caller obligations | No `DerefMut`, `AsMut`, or `BorrowMut` on pinned handles. Mutable access goes through `Pin<&mut T>`. |
| HND-05 | Thread transfer | Compile time | Typed slabs are `Send` for `T: Send` and are `!Sync`. Byte slabs are `Send` and `!Sync`. Slot handles are `!Send` and `!Sync`. |
| HND-11 | Drop an unreleased handle or nonempty slab | Runtime in debug builds | Leak diagnostics panic, except while already unwinding when `std` is enabled. They do not release values. Free pinned occupants before any backing storage is invalidated. |
