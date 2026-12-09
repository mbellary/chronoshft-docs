---
spec_id: SLT-03
title: Reader topology and consumption
crate: nexus-slot
status: Draft
version: 0.1.0
satisfies:
  - "src/spsc.rs (Reader and read)"
  - "src/spmc.rs (SharedReader, Clone and read)"
  - "src/lib.rs (atomic payload load)"
verified_by:
  - "src/spsc.rs (read_consumes_value, cross_thread_write_read, large_struct_integrity)"
  - "src/spmc.rs (two_readers_independent_consumption, clone_after_read_starts_at_parent_position, clone_before_read_both_see_value, cross_thread_two_readers)"
  - tests/loom_spsc.rs
  - tests/loom_spmc.rs
---

# SLT-03 — Reader topology and consumption

**A reader returns a complete snapshot once per observed sequence and records progress in its own handle.**

## Layer A: Language-agnostic contract

**Readers share the published payload, and each tracks what it has already seen.**

### 1. Purpose & scope

**Use one reader for a single consumer or duplicate a shared reader for independent consumers.**

Single-producer, single-consumer (SPSC) provides one writer and one reader. Single-producer, multiple-consumer (SPMC) provides one writer and allows multiple reader handles. A reader consumes a publication by recording its sequence locally. The bytes stay in the shared cell, and slower readers can miss overwritten publications.

### 2. Domain model & invariants

**Give each handle a private last-seen sequence and a reference to the same payload.**

| Req ID | Rule | Invariant |
|---|---|---|
| READ-001 | Topology | A single-reader handle cannot be duplicated. A shared reader can be duplicated, starting the new handle at the parent's current last-seen sequence. Later progress is independent. |
| READ-002 | Empty or seen | A fresh handle starts with last-seen sequence 2. An observed sequence of zero or a sequence equal to last seen yields no value. Neither outcome advances the handle. |
| READ-003 | Coherent, owned result | A read can return a private copy only when the sequence was even, nonzero, and unseen before the copy, and the second sequence observation matches. The value remains usable after a later write or endpoint drop. |
| READ-004 | Retry without progress | An odd sequence or mismatched validation check causes a retry with the same last-seen sequence. The read can repeat without a fixed retry count. |
| READ-005 | Single consumption position | Plain and versioned reads advance the same private last-seen sequence only on success. |

A clone inherits the source handle's position. If the source already read the current publication, the clone initially has nothing to read. If the source has yet to read that publication, both handles may read it. The validation assumes the sequence cannot repeat during one copy attempt due to a full counter cycle. See the wrap and alias limits. [Update checks and version tracking](04-update-checks-and-version-tracking.md)

### 3. Operations & state transitions

**Check the sequence before copying and accept the private copy only after validating it.**

| State at this step | Action | Reader state or output |
|---|---|---|
| Initial sample `S1` is zero or equals this reader's last seen | Finish immediately. | Return no value. Leave last seen unchanged. |
| `S1` is odd | Wait briefly and retry the sample. | No state change. |
| `S1` is even, nonzero, and different from last seen | Order the sample before the copy. Copy the payload using the same atomic units as publication. Order the copy before sampling `S2`. | Hold the candidate in private scratch. |
| `S2 != S1` | Discard the candidate and retry. | No state change. |
| `S2 == S1` | Record `S1` as last seen and return the candidate by value. | The publication is now consumed by this handle. |
| Duplicate a shared reader | Copy its last-seen sequence and retain the shared cell. | Return an independent handle at the same position. |

A no-value result means the observed sequence did not identify an unseen publication for this handle. A concurrent writer may publish immediately afterward. There is no sleep or notification protocol. Check peer lifetime separately. [Endpoint lifecycle](05-endpoint-lifecycle.md)

### 4. Acceptance criteria (Gherkin)

**Prove that reading through one handle does not consume another handle's publication.**

```gherkin
Feature: Reader topology and consumption

  Scenario: Readers advance independently (READ-001, READ-003)
    Given a shared reader A and a clone B made before any publication
    When the writer publishes value 42 and A reads it
    Then B can still read 42
    And A returns no value on a second read before another publication

  Scenario: Cloning inherits the parent's position (READ-001, READ-002)
    Given reader A already consumed value 42
    When reader B is cloned from A
    Then B initially has no value to read
    And A and B can both read the next publication independently

  Scenario: Reject a copy if the sequence changes (READ-003, READ-004)
    Given a reader copying an unseen snapshot at sequence 4
    When the copy is followed by a validation sample of sequence 6
    Then the candidate is discarded
    And the reader's last-seen sequence remains unchanged before retrying
```

## Layer B: Rust target binding

**Return `Option<T>` by value, pass endpoints across threads only when the payload is `Send`, and implement `Clone` only for the shared reader.**

### 1. Public signatures & attributes

**A read requires mutable access to one handle, and cloning the shared reader needs only a shared reference to its current position.**

| Location | Public declaration or trait |
|---|---|
| `spsc::Reader<T>`, `T: Pod` | `#[inline] pub fn read(&mut self) -> Option<T>` |
| `spmc::SharedReader<T>`, `T: Pod` | `#[inline] pub fn read(&mut self) -> Option<T>` |
| `spmc::SharedReader<T>` | `impl<T> Clone for SharedReader<T>` with `fn clone(&self) -> Self`. The payload need not implement `Clone`. |
| Both writer types and both reader types | `unsafe impl<T: Send> Send` on each endpoint, permitting ownership transfer across threads. |

Run the example with the pinned dependency. [Dependency setup](README.md#5-how-to-use-the-crate)

```rust
use nexus_slot::spmc;

fn main() {
    let (mut writer, mut strategy) = spmc::shared_slot::<u64>();
    let mut display = strategy.clone();

    writer.write(42);
    assert_eq!(strategy.read(), Some(42));
    let mut late_reader = strategy.clone();

    assert_eq!(display.read(), Some(42));
    assert_eq!(late_reader.read(), None);

    writer.write(43);
    assert_eq!(strategy.read(), Some(43));
    assert_eq!(display.read(), Some(43));
    assert_eq!(late_reader.read(), Some(43));
}
```

### 2. Memory & performance guarantees

**An empty or already-seen read avoids the payload copy, while each validation attempt copies at most one payload.**

- **No new publication.** Perform one relaxed sequence load and constant comparisons when the first sample is zero or equals last seen.
- **Copy attempt.** A nonzero, unseen, even sample leads to two sequence loads in total, two acquire fences, and `O(1 + size_of::<T>())` copy work. Use a local `MaybeUninit<T>` candidate. A discarded candidate invokes no payload destructor.
- **Progress.** An odd sample may spin. A changed sample may require another full copy. A read has no finite worst-case step bound under repeated interference, so size reader budgets for possible retries.
- **Clone cost.** Clone one strong `Arc` reference and copy one `usize`. Work and extra handle storage are `O(1)`. Cloning does not allocate another payload or copy its bytes.
- **Allocation and cache traffic.** Reading allocates no heap storage. Many readers share the payload and sequence cache lines, so elapsed time depends on target cache topology and writer activity.

### 3. Compile-time vs. runtime boundary

**Use types to enforce per-handle ownership and the sequence protocol to validate the copy at runtime.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| READ-001 | Select reader duplication and thread transfer | Compile time | Provide `Clone` only for `SharedReader<T>`. Require `T: Send` when moving a handle across a thread boundary. |
| READ-001 | Inherit progress | Runtime | Copy `cached_seq` and clone the `Arc` without copying `T`. |
| READ-002, READ-004 | Detect empty, seen, or busy | Runtime | Load `AtomicUsize` with `Relaxed`. Check zero and equality first. On odd, pause with a spin hint in the production path and retry. |
| READ-003, READ-004 | Validate an owned candidate | Runtime | Relaxed sequence load → acquire fence → relaxed atomic payload loads → acquire fence → relaxed sequence load. Retry on mismatch. Convert `MaybeUninit<T>` to `T` only after a matching validation sample. |
| READ-005 | Advance once | Runtime | Assign `cached_seq = S1` after validation for both plain and versioned reads. |
