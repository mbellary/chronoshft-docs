---
spec_id: SLAB-05
title: Reference-counted ownership
crate: nexus-slab
status: Draft
version: 0.1.0
satisfies:
  - Cargo.toml
  - src/lib.rs
  - src/rc/mod.rs
  - src/rc/bounded.rs
  - src/rc/unbounded.rs
verified_by:
  - src/rc/bounded.rs (unit tests)
  - src/rc/unbounded.rs (unit tests)
  - src/rc/mod.rs (doctests)
  - tests/miri_tests.rs
---

# SLAB-05 — Reference-counted ownership

**Several handles on one thread can share a value, and the last explicitly released handle drops it and returns its slot.**

## Layer A: Language-agnostic contract

**Track how many release obligations exist and allow only one active borrow of the value at a time.**

### 1. Purpose & scope

**Use reference counting when multiple components on the same thread need their own handles to one stored value.**

For example, a scheduler holds one handle and its cancellation component holds another. Releasing the cancellation handle leaves the scheduler's handle valid. Use synchronized shared ownership for access across threads. Use the ordinary slot contract when one owner needs pinned access or to take a value out of storage. [SLAB-03](03-handle-lifecycle-and-pinning.md)

### 2. Domain model & invariants

**Each occupied reference-counted slot stores a count and a flag that records whether its value is borrowed.**

#### 2.1 Definitions

**A reference count records outstanding handles, and a guard represents temporary access to the value.**

A *read guard* grants shared read access. A *write guard* grants exclusive mutable access. The count includes a handle temporarily represented by a raw token. The guard uses the underlying handle to keep its access alive and contributes no additional count.

#### 2.2 Invariants

**A live slot has a positive count and permits at most one active guard of either kind.**

| Req ID | Rule | Invariant |
| --- | --- | --- |
| REF-01 | Handle accounting | Allocation starts with count 1 and borrow flag clear. Count equals outstanding release obligations, including raw tokens. |
| REF-02 | Single guard | At most one read or write guard exists for a slot across all its handles. Acquiring the guard sets the flag and dropping it clears the flag. Forgetting the guard leaves the flag set, so further guarded borrows panic. |
| REF-03 | Lifetime and origin | All live handles and guards depend on the originating slab. Release obligations must be discharged at that slab before teardown. End all access before the final release. |
| REF-04 | Counter range | For a state word of W bits, the live count is in 1 through 2^(W−1) − 1. The top bit records the borrow flag. A clone requires room to increment within the count bits. |
| REF-05 | Thread scope | The slab, handles, and guards stay on one thread. Update the state word without cross-thread synchronization. |

### 3. Operations & state transitions

**Clone adds one obligation, borrow acquires a single guard, and each explicit release removes one obligation.**

| Req ID | Operation | Input and post-condition |
| --- | --- | --- |
| REF-06 | Allocate | Initialize the value, count = 1, and borrow = clear. Apply the fixed-capacity or growth policy of the slab. |
| REF-07 | Clone | Increase the count by one and return a handle to the same cell. Preserve the borrow bit and the value. |
| REF-08 | Borrow | If the flag is already set, panic without changing it. Otherwise set it and return the requested kind of guard. Dropping the guard clears the flag and preserves the count. |
| REF-09 | Release | Consume the handle, decrement the count, and preserve any borrow belonging to a surviving handle. When the count becomes zero, drop the value once in place and return the slot. The last release requires all borrows ended. |
| REF-10 | Raw conversion | Consuming a handle into a raw token preserves its count. Recover exactly one handle per outstanding raw obligation. Raw value pointers bypass the guard, so the caller must enforce access and lifetime rules directly. |
| REF-11 | Drop without release | Ordinary handle destruction performs no decrement and grants no reuse. Explicit release is required. Guards, in contrast, automatically clear the borrow bit on normal drop. |

```text
Allocate     Clone             Borrow via A     Drop guard     Free A      Free B
A, count 1   A+B, count 2      count 2, busy    count 2, idle  B, count 1  slot vacant
```

If the final value destructor panics before returning, the count has already reached zero and the slot has yet to rejoin the free list. Do not retry the release. Use non-panicking destructors when continued reuse is required.

### 4. Acceptance criteria (Gherkin)

**Verify clone accounting, guard exclusion, raw ownership, and last-release cleanup.**

```gherkin
Feature: Reference-counted ownership

  Scenario: Release only on the last handle (REF-01, REF-07, REF-09)
    Given a value with a destructor counter and two handles to its slot
    When the first handle is freed
    Then the second handle observes count 1 and the destructor counter is zero
    When the second handle is freed
    Then the destructor counter is one and the slot is available again

  Scenario: Even two reads conflict (REF-02, REF-08)
    Given two handles and an active read guard from one
    When the other requests a read guard
    Then the second request panics without revoking the first guard
    When the first guard ends
    Then a new read or write guard can be acquired

  Scenario: Preserve the count across a raw round trip (REF-01, REF-10)
    Given a live handle at count 1
    When it is consumed into a raw token and validly reconstructed once
    Then the reconstructed handle reports count 1
    And explicit release drops the value once

  Scenario: Reject a cross-thread handle transfer (REF-05)
    Given a Rust test that requires RcSlot<u64> to implement Send
    When it is compiled with the rc feature
    Then the requirement fails type checking
```

## Layer B: Rust target binding

**Enable `rc` and choose the bounded or unbounded variant while keeping each handle on the issuing thread.**

### 1. Public signatures & attributes

**Use `RcSlot` to own a release obligation and `Ref` or `RefMut` to access the value.**

The types `RcSlot<T>`, `Ref<'a, T>`, and `RefMut<'a, T>` are re-exported from the crate root. The associated storage type is `nexus_slab::rc::RcCell<T>` with `#[repr(C)]`. The receivers below are `rc::bounded::Slab<T>` and `rc::unbounded::Slab<T>`.

| Receiver | Signature |
| --- | --- |
| Bounded | `pub unsafe fn with_capacity(capacity: usize) -> Self`, `pub fn try_alloc(&self, value: T) -> Result<RcSlot<T>, Full<T>>` |
| Unbounded | `pub unsafe fn with_chunk_capacity(chunk_capacity: usize) -> Self`, `pub fn reserve_chunks(&self, count: usize)` |
| Unbounded | `pub fn chunk_capacity(&self) -> usize`, `pub fn chunk_count(&self) -> usize` |
| Both | `pub fn alloc(&self, value: T) -> RcSlot<T>`, `pub fn free(&self, handle: RcSlot<T>)`, `pub fn capacity(&self) -> usize` |
| Both | `#[doc(hidden)] pub fn contains_ptr(&self, ptr: *const ()) -> bool` |
| `rc::unbounded::Builder` | `pub fn new() -> Self`, `pub fn chunk_capacity(self, cap: usize) -> Self`, `pub fn initial_chunks(self, n: usize) -> Self`, `pub unsafe fn build<T>(self) -> Slab<T>` |
| `RcSlot<T>` | `pub fn refcount(&self) -> usize`, `pub fn borrow(&self) -> Ref<'_, T>`, `pub fn borrow_mut(&self) -> RefMut<'_, T>` |
| `RcSlot<T>` | `pub fn as_ptr(&self) -> *mut RcCell<T>`, `pub fn into_raw(self) -> *mut RcCell<T>`, `pub unsafe fn from_raw(ptr: *mut RcCell<T>) -> Self` |
| `RcSlot<T>` | `pub unsafe fn value_ptr(&self) -> *const T`, `pub unsafe fn value_ptr_mut(&self) -> *mut T` |
| `RcCell<T>` | `pub fn value_ptr(&self) -> *mut T`. Dereferencing the pointer requires valid exclusive or shared access as appropriate. |

`RcSlot<T>` implements `Clone` without a `T: Clone` bound. Both guards implement `Deref<Target = T>` and `Drop`. Only `RefMut` implements `DerefMut`. The guard's lifetime is tied to the borrowed handle. The builder implements `Clone`, `Default`, and `Debug` and inherits 256 slots per chunk and zero initial chunks. The pointer membership query inherits the backing slab's address-range check. It does not validate the owner of a live handle.

```rust
use nexus_slab::rc::bounded::Slab;

fn main() {
    // SAFETY: Both handles stay local and are explicitly freed through this slab.
    let slab = unsafe { Slab::with_capacity(1) };
    let scheduler = slab.alloc(41_u64);
    let cancellation = scheduler.clone();

    *cancellation.borrow_mut() = 42;
    slab.free(cancellation);
    let remaining = scheduler.refcount();
    let value = *scheduler.borrow();
    slab.free(scheduler);

    assert_eq!((remaining, value), (1, 42));
}
```

### 2. Memory & performance guarantees

**One native word carries both the borrow bit and the count, and clones reuse the same value storage.**

Store a `Cell<usize>` at offset zero of `RcCell<T>`, followed by `UnsafeCell<ManuallyDrop<T>>` at the offset required by T's alignment. The top bit of the native word is the borrow flag and the lower bits hold the count. On a 64-bit target this uses an 8-byte state word and 63 count bits. With 8-byte pointer and native-word alignment, a `u64` occupant uses a 16-byte cell. In a vacant cell, the native state word and free link occupy the same region. The handles and guards carry one pointer and type or lifetime markers.

Clone, borrow, guard drop, and non-final release use O(1) bookkeeping and no heap allocation. Final release can run user cleanup and inherits O(1) bounded or O(number of chunks) growable slot return. Initial allocation inherits the selected storage policy.

### 3. Compile-time vs. runtime boundary

**The compiler keeps reference-counted storage thread-local, while a per-slot borrow flag enforces exclusivity across clones.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| REF-05 | Transfer or share across threads | Compile time | Both slabs, handles, and guards are `!Send` and `!Sync`. |
| REF-08 | Existing guard for the slot | Runtime | Both borrow modes panic if the flag is set. This includes read followed by read. |
| REF-04, REF-07 | Count overflow or underflow | Runtime diagnostic | Internal bounds assertions are debug-only. Respect the representable count range and release each obligation once. No overflow recovery API is provided. |
| REF-03, REF-10 | Wrong slab, stale raw token, or conflicting raw access | Unsafe caller contract | Preserve origin, lifetime, and exclusivity. Do not rely on a final-release debug check to detect every wrong-slab call. |
| REF-11 | Drop an unreleased handle | Runtime diagnostic | With debug assertions, handle drop panics except while already unwinding with `std`. It never substitutes for calling `free`. |
| REF-05, REF-06 | Optional reference-counted API | Compile time | Enable `rc` and either default `std` or `alloc`. Disabling both `std` and `alloc` is a compile error for the crate. |
