---
spec_id: NID-01
title: Snowflake generation
crate: nexus-id
status: Draft
version: 0.1.0
satisfies:
  - src/snowflake.rs
verified_by:
  - tests/lifecycle.rs
---

# NID-01 — Snowflake generation

**A Snowflake generator gives each event a number made from a caller-supplied tick, a worker number, and a counter for that tick.**

## Layer A — Language-agnostic contract

**A Snowflake generator gives each event a number made from a caller-supplied tick, a worker number, and a counter for that tick.**

Let W be the integer width, T the tick width, K the worker width, and S the sequence width. Require T ≥ 1, S ≥ 1, K ≥ 0, and T + K + S ≤ W. The supported widths are 32 and 64. Each field of width n holds values from 0 through 2ⁿ − 1. A zero-width worker field permits worker 0 only.

| Rule | Input and output |
| --- | --- |
| SF-01 | At construction reject a worker above 2ᴷ − 1. Store the worker shifted left by S. Initialize the last tick to the unsigned 64-bit maximum and the sequence to 0. |
| SF-02 | Reject a tick greater than 2ᵀ − 1 with the supplied tick and the maximum. Preserve all state on this failure. |
| SF-03 | For a different tick, store that tick and reset the sequence to 0. For an equal tick, increment the sequence. |
| SF-04 | If the incremented counter exceeds 2ˢ − 1, return exhaustion with the tick and maximum sequence. The implementation has already incremented its counter. Resume at a later tick. |
| SF-05 | On success return `(tick << (K + S)) OR (worker << S) OR sequence` as the low W bits. Read signed outputs as a W-bit two's-complement integer. |

The caller supplies nondecreasing ticks and coordinates worker numbers, including across restarts. The equality check in SF-03 also resets on decreasing ticks, which can reissue an earlier ID. After exhaustion, stop polling with the same tick. The stored counter is an unsigned 64-bit integer and unbounded retries can reach arithmetic overflow. Signed numeric ordering changes when the sign bit becomes set.

### Acceptance criteria

**Check tick rollover, both failure paths, and the signed boundary.**

| Given | When | Then |
| --- | --- | --- |
| W=32, T=4, K=2, S=1, worker=2 | Generate at ticks 3, 3, 3, 4 | Return 28, 29, exhaustion with maximum sequence 1, then 36. |
| The same layout | Construct worker 4 or supply tick 16 to a valid generator | Return worker maximum 3 or tick maximum 15 respectively. |
| Signed W=32, T=30, K=0, S=2 | Generate the first ID at tick 2²⁹ | Return the bit pattern 0x80000000 as the minimum signed 32-bit integer. |

## Layer B — Rust binding

**Use a const-generic layout and give each generator one mutable owner.**

- **Public types.** `Snowflake<T: IdInt, const TS: u8, const WK: u8, const SQ: u8>` has aliases `Snowflake32`, `Snowflake64`, `SnowflakeSigned32`, and `SnowflakeSigned64`. The sealed `IdInt` trait supports `u32`, `u64`, `i32`, and `i64`, and exposes `BITS`, `from_raw(u64)`, and `to_raw(self) -> u64` using integer casts.
- **Construction.** `try_new(worker: u64) -> Result<Self, WorkerIdError>` forces compile-time layout checking when instantiated. `new(worker: u64) -> Self` panics on a bad worker. `WorkerIdError` carries `worker` and `max`.
- **Generation.** `next(&mut self, tick: u64) -> Result<T, SnowflakeError>` returns `TimestampOverflow { tick, max }` or `Exhausted(SequenceExhausted { tick, max_sequence })`. Error fields are `u64`. The unsigned aliases also expose `next_id` and `next_mixed` with the same input and errors and typed results.
- **Inspection.** `worker()`, `sequence()`, and `last_tick()` return `u64`. The associated constants are `WORKER_MAX`, `SEQUENCE_MAX`, and `TIMESTAMP_MAX`. `unpack(id: T) -> (u64, u64, u64)` converts with `IdInt::to_raw`, shifts for the tick, then shifts and masks for the worker and masks for the sequence. Negative `i32` values sign-extend during the cast, so the tick from this method can include those extra high bits. Use the unsigned typed wrapper for width-limited extraction.
- **Raw mixing.** `mixed(&mut self, tick: u64) -> Result<T, SnowflakeError>` calls `next` and multiplies the cast result by the 64-bit multiplier in the packed-ID specification, modulo 2⁶⁴, before casting back to T. For 32-bit typed mixing use `next_mixed`, which uses the 32-bit multiplier.
- **Memory and performance.** Generator state consists of three `u64` fields plus a zero-sized type marker. Layout constants require no per-instance storage. Generation is O(1), runs without heap allocation or clock reads, and is available with default features disabled. Rust does not promise a stable field layout for the generator.

