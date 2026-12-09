---
spec_id: NID-01
title: Snowflake generation
crate: nexus-id
status: Draft
version: 0.1.0
satisfies:
  - src/snowflake.rs
verified_by:
  - src/snowflake.rs (unit tests)
  - tests/lifecycle.rs
---

# NID-01 — Snowflake generation

**A Snowflake generator gives each event a number made from a caller-supplied tick, a worker number, and a counter for that tick.**

## Layer A: Language-agnostic contract

**The contract defines the values and observable behavior required of an implementation.**

### 1. Purpose & scope

**A Snowflake generator gives each event a number made from a caller-supplied tick, a worker number, and a counter for that tick.**

### 2. Domain model & invariants

**Every operation uses the same value model and representation limits.**

#### 2.1 Definitions

**These terms identify the inputs, stored values, and outputs.**

- **Tick.** A caller-supplied, nondecreasing integer such as elapsed milliseconds.
- **Worker.** An integer that distinguishes generators sharing an ID space.
- **Sequence.** A counter that distinguishes IDs from the same worker in one tick.
- **Layout.** W is the backing integer width. T, K, and S are the tick, worker, and sequence widths. Bit 0 is the least significant bit.

#### 2.2 Invariants

**These constraints determine which values and layouts the contract supports.**

| Req ID | Condition | Invariant |
| --- | --- | --- |
| SF-L01 | Backing width | W is 32 or 64. |
| SF-L02 | Field widths | T ≥ 1, K ≥ 0, S ≥ 1, and T + K + S ≤ W. |
| SF-L03 | Field placement | Sequence starts at bit 0, worker at S, and tick at K + S. Unused upper bits in a generated value are zero. |
| SF-L04 | Field range | A field of width n admits 0 through 2ⁿ − 1. K = 0 therefore admits worker 0 only. |

### 3. Operations & state transitions

**Construction checks the worker, and each generation call either advances the per-tick counter or returns a capacity error.**

| Rule | Input and output |
| --- | --- |
| SF-01 | At construction reject a worker above 2ᴷ − 1. Store the worker shifted left by S. Initialize the last tick to the unsigned 64-bit maximum and the sequence to 0. |
| SF-02 | Reject a tick greater than 2ᵀ − 1 with the supplied tick and the maximum. Preserve all state on this failure. |
| SF-03 | For a different tick, store that tick and reset the sequence to 0. For an equal tick, increment the sequence. |
| SF-04 | If the incremented counter exceeds 2ˢ − 1, return exhaustion with the tick and maximum sequence. The implementation has already incremented its counter. Resume at a later tick. |
| SF-05 | On success return `(tick << (K + S)) OR (worker << S) OR sequence` as the low W bits. Read signed outputs as a W-bit two's-complement integer. |

The caller supplies nondecreasing ticks and coordinates worker numbers, including across restarts. The equality check in SF-03 also resets on decreasing ticks, which can reissue an earlier ID. After exhaustion, stop polling with the same tick. The stored counter is an unsigned 64-bit integer and unbounded retries can reach arithmetic overflow. Signed numeric ordering changes when the sign bit becomes set.

### 4. Acceptance criteria (Gherkin)

**Each scenario links its expected result to the rules it exercises.**

```gherkin
Feature: Snowflake generation

  Scenario: Exhaust a tick and resume on the next tick (SF-03, SF-04, SF-05)
    Given a 32-bit layout with widths 4, 2, and 1 and worker 2
    When the generator receives ticks 3, 3, 3, and 4
    Then the results are 28, 29, exhaustion at tick 3 with maximum sequence 1, and 36

  Scenario: Reject an oversized worker (SF-01)
    Given a 32-bit layout with two worker bits
    When checked construction receives worker 4
    Then construction returns worker 4 and maximum worker 3

  Scenario: Reject an oversized tick without changing state (SF-02)
    Given a 32-bit layout with four tick bits and last tick 3
    When generation receives tick 16
    Then generation returns tick 16 and maximum tick 15
    And the last tick and sequence retain their previous values

  Scenario: Interpret the signed boundary (SF-05)
    Given a signed 32-bit layout with widths 30, 0, and 2
    When the first tick is 536870912
    Then the bit pattern is 0x80000000 and the signed result is -2147483648
```

## Layer B: Rust target binding

**The Rust binding specifies the public API, resource guarantees, and phase of enforcement.**

### 1. Public signatures & attributes

**Use a const-generic layout and give each generator one mutable owner.**

- **Public types.** `Snowflake<T: IdInt, const TS: u8, const WK: u8, const SQ: u8>` has aliases `Snowflake32`, `Snowflake64`, `SnowflakeSigned32`, and `SnowflakeSigned64`. The sealed `IdInt` trait supports `u32`, `u64`, `i32`, and `i64`, and exposes `BITS`, `from_raw(u64)`, and `to_raw(self) -> u64` using integer casts.
- **Construction.** `try_new(worker: u64) -> Result<Self, WorkerIdError>` forces compile-time layout checking when instantiated. `new(worker: u64) -> Self` panics on a bad worker. `WorkerIdError` carries `worker` and `max`.
- **Generation.** `next(&mut self, tick: u64) -> Result<T, SnowflakeError>` returns `TimestampOverflow { tick, max }` or `Exhausted(SequenceExhausted { tick, max_sequence })`. Error fields are `u64`. The unsigned aliases also expose `next_id` and `next_mixed` with the same input and errors and typed results.
- **Inspection.** `worker()`, `sequence()`, and `last_tick()` return `u64`. The associated constants are `WORKER_MAX`, `SEQUENCE_MAX`, and `TIMESTAMP_MAX`. `unpack(id: T) -> (u64, u64, u64)` converts with `IdInt::to_raw`, shifts for the tick, then shifts and masks for the worker and masks for the sequence. Negative `i32` values sign-extend during the cast, so the tick from this method can include those extra high bits. Use the unsigned typed wrapper for width-limited extraction.
- **Raw mixing.** `mixed(&mut self, tick: u64) -> Result<T, SnowflakeError>` calls `next` and multiplies the cast result by the 64-bit multiplier in [the packed-ID specification](02-packed-ids-and-lookup-keys.md), modulo 2⁶⁴, before casting back to T. For 32-bit typed mixing use `next_mixed`, which uses the 32-bit multiplier.

### 2. Memory & performance guarantees

**The generator stores three 64-bit words of state and performs bounded work per ID.**

The state fields hold the shifted worker, last tick, and sequence. Widths are compile-time constants and the type marker is zero-sized. The Rust type has no stable external field layout. Generation uses O(1) integer operations, without heap allocation, clock reads, or locking, and works with default features disabled.

### 3. Compile-time vs. runtime boundary

**The enforcement phase determines whether an invalid input is rejected by Rust, by the API, or by the caller.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| SF-L01, SF-L02 | Select backing type and widths | Compile time | Sealed `IdInt` selects the four primitives. The constructor evaluates a const assertion for the widths. |
| SF-01 | Worker exceeds its field | Runtime | `try_new` returns `WorkerIdError`. `new` panics. |
| SF-02, SF-04 | Tick is oversized or its sequence is exhausted | Runtime | `next` returns the corresponding `SnowflakeError` variant. |
| SF-03 | Tick goes backward or a worker is reused | Caller | Coordinate ticks and worker assignment across processes and restarts. |
