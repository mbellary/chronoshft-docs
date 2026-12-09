---
spec_id: SLT-02
title: Publication and overwrite
crate: nexus-slot
status: Draft
version: 0.1.0
satisfies:
  - "src/lib.rs (atomic payload store and load)"
  - "src/spsc.rs (Writer::write)"
  - "src/spmc.rs (Writer::write)"
verified_by:
  - "src/spsc.rs (multiple_writes_before_read_conflates, data_integrity, large_struct_integrity)"
  - "src/spmc.rs (multiple_writes_conflate, cross_thread_data_integrity)"
  - tests/loom_spsc.rs
  - tests/loom_spmc.rs
  - tests/miri_tests.rs
---

# SLT-02 — Publication and overwrite

**Each write replaces one complete snapshot without waiting for readers to consume it.**

## Layer A: Language-agnostic contract

**Keep one shared payload and mark when its bytes belong to a completed publication.**

### 1. Purpose & scope

**Publish complete state that can safely replace an earlier state.**

For example, publish the current bid and ask together. If bids 100 and 101 both arrive before the next reader check, the reader can use the later quote. A stream of order fills requires a handoff that retains each fill.

### 2. Domain model & invariants

**Use one writer and a sequence counter whose parity identifies a write in progress.**

| Req ID | Rule | Invariant |
|---|---|---|
| PUB-001 | Sole publisher | One writer owns the local sequence. A publish operation has exclusive mutable access to that writer. |
| PUB-002 | Sequence | On a target with a `W`-bit counter, arithmetic is modulo `2^W`. The writer starts at even sequence 2. An odd number means the payload is being written. An even number marks a stable state, subject to the initial and zero-sentinel rules. |
| PUB-003 | Whole replacement | Each publication replaces all payload bytes. A reader can accept a value only after validating a nonzero stable sequence around its copy. Counter reuse limits this validation if a full sequence cycle fits in a single copy attempt. |
| PUB-004 | Conflation | The writer can replace a value before any reader sees it. Every call advances the counter, including calls with equal bytes and calls made after all readers drop. |
| PUB-005 | Producer progress | Publication requires no reader acknowledgment, capacity check, waiting, or retry. |

The counter width and the reserved zero sequence affect versioned reads at wraparound. [Update checks and version tracking](04-update-checks-and-version-tracking.md)

### 3. Operations & state transitions

**Mark the write in progress before changing bytes, then mark it complete after the final byte is stored.**

Let `S` be the current even local sequence. One call with an eligible `N`-byte value performs these steps in order.

| Step | Shared sequence | Effect |
|---|---|---|
| Start | `(S + 1) mod 2^W` | Publish an odd marker ordered before the first payload store. |
| Copy | Odd | Store all `N` payload bytes into the shared cell using data-race-safe atomic units. |
| Complete | `(S + 2) mod 2^W` | Order all payload stores before publishing the new even value. Store that value in the local writer sequence too. |

The call returns after the completion marker is stored. A racing reader can return an earlier complete publication if it validates the copy before seeing the later one. An overlapping copy that observes a changed sequence must retry. [Reader topology and consumption](03-reader-topology-and-consumption.md)

### 4. Acceptance criteria (Gherkin)

**Test overwrite behavior, equal-value publications, and coherent copies during races.**

```gherkin
Feature: Publication and overwrite

  Scenario: Only the latest of several completed writes is available (PUB-004, PUB-005)
    Given an empty slot and an idle reader
    When the writer publishes A, B, and C in order
    Then all three calls complete without reader participation
    And a subsequent read returns C

  Scenario: Equal payloads form separate publications (PUB-002, PUB-004)
    Given a reader that consumed the value 42
    When the writer publishes 42 again
    Then a fresh read returns 42 again

  Scenario: Reject a mixed copy (PUB-003)
    Given a stable two-field snapshot (100, 101)
    When a reader's copy overlaps a publication of (102, 103)
    Then any returned snapshot is a complete publication
    And no returned snapshot combines a field from each publication
```

## Layer B: Rust target binding

**Write through the unique mutable writer and coordinate payload access with sequence markers and fences.**

### 1. Public signatures & attributes

**Both writer types expose an infallible overwrite with no return payload.**

| Location | Public declaration |
|---|---|
| `spsc::Writer<T>`, `T: Pod` | `#[inline] pub fn write(&mut self, value: T)` |
| `spmc::Writer<T>`, `T: Pod` | `#[inline] pub fn write(&mut self, value: T)` |

Run the example with the pinned dependency. [Dependency setup](README.md#5-how-to-use-the-crate)

```rust
use nexus_slot::spsc;

fn main() {
    let (mut writer, mut reader) = spsc::slot::<[u64; 2]>();
    writer.write([100, 101]);
    writer.write([102, 103]);
    assert_eq!(reader.read(), Some([102, 103]));
    assert_eq!(reader.read(), None);

    writer.write([102, 103]);
    assert_eq!(reader.read(), Some([102, 103]));
}
```

### 2. Memory & performance guarantees

**For a fixed payload type, a publication performs one bounded copy and constant sequence work without allocating.**

- **Sequence work.** Perform two relaxed stores to the shared `AtomicUsize` and two release fences. The writer advances its local counter with wrapping arithmetic and avoids an atomic load or compare-and-swap on that counter.
- **Copy width.** Let `N = size_of::<T>()` and `U = size_of::<usize>()`. When `align_of::<T>() >= align_of::<usize>()`, perform `N / U` relaxed `AtomicUsize` stores and `N % U` relaxed `AtomicU8` stores for the tail. Otherwise perform `N` relaxed byte stores. Use the same width-selection rule on reads, and ensure the payload address and target support the chosen atomic alignment.
- **Memory ownership.** Store exactly one payload in the shared cell. The write path creates no queue, per-reader copies, or per-publication allocation. A zero-sized payload still performs the sequence operations.
- **Timing.** Work is `O(1 + N)` in payload size and independent of reader count in operation count. Cache contention and scheduling affect elapsed time.

### 3. Compile-time vs. runtime boundary

**Use Rust ownership to prevent competing writers and runtime atomics to order the publication.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| PUB-001 | Exclusive access to writer | Compile time | Writer types provide no `Clone`. `write` requires `&mut self`. |
| PUB-002 | Correct marker arithmetic | Runtime | Set the odd marker with `S.wrapping_add(1)`, and set the even marker and cached writer sequence with `S.wrapping_add(2)`. |
| PUB-003 | Order metadata and payload | Runtime | Relaxed odd store → release fence → relaxed atomic payload stores → release fence → relaxed even store. Access shared bytes through raw pointers derived from `UnsafeCell`. Pair this protocol with the reader-side checks and fences. |
| PUB-004, PUB-005 | Reuse the cell without consulting readers | Runtime | Overwrite all payload bytes without checking last-seen state, reference counts, or available capacity. |
