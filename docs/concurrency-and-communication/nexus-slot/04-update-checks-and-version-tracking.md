---
spec_id: SLT-04
title: Update checks and version tracking
crate: nexus-slot
status: Draft
version: 0.1.0
satisfies:
  - "src/spsc.rs (Reader::has_update and Reader::read_versioned)"
  - "src/spmc.rs (SharedReader::has_update and SharedReader::read_versioned)"
verified_by:
  - "src/spsc.rs (has_update_does_not_consume, read_versioned_returns_version, read_versioned_detects_conflation, read_versioned_none_before_first_write)"
  - "src/spmc.rs (has_update_does_not_consume)"
  - "tests/loom_spsc.rs (read_versioned_consistent)"
---

# SLT-04 — Update checks and version tracking

**An update check leaves reader progress untouched, and a versioned read returns the sequence-derived version of the snapshot it consumes.**

## Layer A: Language-agnostic contract

**Use the version to count skipped publications only over an interval where counter wrap can be ruled out.**

### 1. Purpose & scope

**Check for pending work cheaply or consume a snapshot with its slot-local publication version.**

A strategy that reads every millisecond can use version gaps to count quote publications it skipped. Each version describes the slot's write sequence, independent of market-feed numbering, timestamps, or payload contents.

### 2. Domain model & invariants

**Derive the version from the same even sequence used to validate the copied bytes.**

| Req ID | Rule | Invariant |
|---|---|---|
| VER-001 | Check without consuming | Sample the shared sequence `S` once. Report true exactly when `S != 0`, `S` is even, and `S` differs from the handle's last-seen sequence. Leave last seen unchanged. |
| VER-002 | Bound version to snapshot | On successful versioned read, return the owned payload and version `S / 2` from the same validated sequence `S`. Update the same last-seen state as a plain read. |
| VER-003 | Publication numbering | For counter width `W`, let `P = 2^(W - 1)`. The completed sequence on write number `n`, counting from one, is `S = 2 × ((n + 1) mod P)`. The first published version is 2. |
| VER-004 | Wrap and alias | A completed sequence of zero is filtered out. After a full cycle, a resting reader can confuse a reused sequence with one already seen. If the sequence repeats during a copy attempt, identical validation samples alone cannot distinguish the two publications. |

The slot cannot be used as a permanent event counter. If the application requires a count across wrap or reconnection, include an application-defined sequence with a defined width and reset policy in the payload.

### 3. Operations & state transitions

**Check with one sample, or read and validate before calculating the version.**

| Operation | Input or case | Output and state transition |
|---|---|---|
| Check for update | Current shared sequence and private last seen | Apply VER-001. A true result does not reserve that publication. A false result can come from observing an in-progress write. |
| Read with version | Read finds no unseen value | Return no value, and leave last seen unchanged. |
| Read with version | Read validates an unseen sequence `S` | Set last seen to `S`, then return the validated payload with `S / 2`. Use the normal retry rules if the sequence changes. |
| Count skips before wrap | Versions `previous` and `current` from successive observations of one slot, with no wrap between them and `current > previous` | Compute `current - previous - 1`. Versions 2 then 5 imply two skipped publications, at versions 3 and 4. |

At the wrap boundary, stable sequences approach `2^W - 2`, then become `0`, then `2`, then `4`. For example, with a reader last seen at `2^W - 2`, a check at zero returns false and a read returns no value. After the next write, sequence 2 yields version 1 for that reader. A fresh handle still holding its initial last-seen sequence of 2 would skip that publication. The first completed zero occurs at write `P - 1` from a fresh slot. On a 32-bit target, that is 2,147,483,647 writes.

### 4. Acceptance criteria (Gherkin)

**Check non-consuming status, payload-version pairing, and the reserved zero sequence.**

```gherkin
Feature: Update checks and version tracking

  Scenario: Inspect a publication twice before consuming it (VER-001, VER-002)
    Given a fresh reader and a first publication with value A
    When the reader checks twice without reading
    Then both checks return true
    And a versioned read returns A with version 2
    And a following plain read returns no value

  Scenario: Count skipped publications before wrap (VER-002, VER-003)
    Given a reader consumed the first publication at version 2
    When the writer publishes three more values before the next read
    Then the next versioned read returns the last value with version 5
    And the number of skipped publications is 2

  Scenario: Filter the zero sequence at wrap (VER-001, VER-004)
    Given a controlled counter state at the maximum even sequence
    And the reader consumed that publication
    When the writer publishes once more and completes with sequence zero
    Then the update check returns false
    And a versioned read returns no value
    When the writer publishes again and completes with sequence two
    Then a versioned read returns the new value with version 1
```

## Layer B: Rust target binding

**Use `has_update()` as a momentary hint and `read_versioned()` to retrieve a coherent value and its version in one call.**

### 1. Public signatures & attributes

**Both reader types expose identical operations for checking updates and reading versions.**

| Location | Public declaration |
|---|---|
| `spsc::Reader<T>` and `spmc::SharedReader<T>`, `T: Pod` | `#[inline] pub fn has_update(&self) -> bool` |
| `spsc::Reader<T>` and `spmc::SharedReader<T>`, `T: Pod` | `#[inline] pub fn read_versioned(&mut self) -> Option<(T, u64)>` |

The output type is always `u64`, even when the underlying `usize` has 32 bits. Plain `u64` wrapping subtraction does not account for the smaller sequence-derived version range or the filtered zero. Establish the interval boundary before using a gap to infer skipped writes.

Run the example with the pinned dependency. [Dependency setup](README.md#5-how-to-use-the-crate)

```rust
use nexus_slot::spsc;

fn main() {
    let (mut writer, mut reader) = spsc::slot::<u64>();
    assert!(!reader.has_update());
    assert_eq!(reader.read_versioned(), None);

    writer.write(10);
    assert!(reader.has_update());
    assert!(reader.has_update());
    assert_eq!(reader.read_versioned(), Some((10, 2)));

    writer.write(11);
    writer.write(12);
    writer.write(13);
    let (value, version) = reader.read_versioned().unwrap();
    assert_eq!(value, 13);
    assert_eq!(version, 5);
    assert_eq!(version - 2 - 1, 2);
    assert_eq!(reader.read(), None);
}
```

### 2. Memory & performance guarantees

**An update check performs one atomic load, and a versioned read adds constant arithmetic to the plain read path.**

- **Status check.** Execute one relaxed load, two equality checks, and a parity check in the logical predicate. Work is `O(1)` and has no payload access, allocation, mutation, or retry.
- **Version calculation.** Convert the already validated sequence to `u64` and divide by two. Store no additional counter in the slot and perform no additional atomic load for the version.
- **Read cost.** A versioned read inherits the plain read's allocation-free payload copy and possible unbounded retries under contention. The result adds one `u64`. [Reader topology and consumption](03-reader-topology-and-consumption.md)

### 3. Compile-time vs. runtime boundary

**Fix counter width at compile time and apply wrap and observation rules at runtime.**

| Req ID | Condition | Phase | Mechanism |
|---|---|---|---|
| VER-001 | Observe current status | Runtime | Load `seq` with `Relaxed` and evaluate `seq != 0 && seq != cached_seq && seq & 1 == 0`. |
| VER-002 | Pair version and payload | Runtime | Use the same validated `seq1` for `cached_seq` and the returned `seq1 as u64 / 2`. |
| VER-003 | Determine counter modulus | Compile time and runtime | `usize::BITS` fixes the width. The writer advances by two with `wrapping_add`. |
| VER-004 | Handle reserved zero and alias | Runtime | Test for zero and equality before copying. No extra epoch is stored. Validate near-wrap behavior using controlled state in a model or a test harness. |
