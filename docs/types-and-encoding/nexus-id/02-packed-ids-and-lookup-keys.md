---
spec_id: NID-02
title: Packed IDs and lookup keys
crate: nexus-id
status: Draft
version: 0.1.0
satisfies:
  - src/snowflake_id.rs
verified_by:
  - tests/lifecycle.rs
---

# NID-02 — Packed IDs and lookup keys

**A typed packed ID preserves the original integer, and a mixed key gives it a reversible form for an identity hasher.**

## Layer A — Language-agnostic contract

**A typed packed ID preserves the original integer, and a mixed key gives it a reversible form for an identity hasher.**

An identity hasher uses an integer key directly instead of scrambling its bits. Packed IDs that differ mainly in high bits can cluster if a table selects buckets using low bits. Mixing multiplies by an odd number so the mapping can be reversed over a fixed-width integer.

| Rule | Operation |
| --- | --- |
| PK-01 | Wrap or unwrap any W-bit unsigned integer without changing its bits. Use a valid Snowflake layout for field access. |
| PK-02 | Read tick as `raw >> (K + S)`, worker as `(raw >> S) AND (2ᴷ − 1)`, sequence as `raw AND (2ˢ − 1)`. The tick includes any upper bits present in a raw value supplied by the caller. |
| PK-03 | Mix by multiplying raw by the width-specific multiplier and keeping the low W bits. Unmix by multiplying by its inverse and keeping the low W bits. |
| PK-04 | Use raw packed values for ordering. Mix only where the lookup table consumes bits directly. Mixing preserves distinctness within one width and gives no cryptographic protection. |

| Width | Multiplier | Inverse |
| --- | --- | --- |
| 32 | `0x9E3779B9` | `0x144CBC89` |
| 64 | `0x9E3779B97F4A7C15` | `0xF1DE83E19937733D` |

### Acceptance criteria

**Verify field extraction and exact round trips at both integer widths.**

| Input | Expected |
| --- | --- |
| Raw 28 with widths 4, 2, 1 | Tick 3, worker 2, sequence 0. |
| Raw 1 at either width | Its mixed value equals the multiplier for that width. |
| Raw 0, 1, and the maximum value at each width | Unmix after mix recovers the original bits. |

## Layer B — Rust binding

**Use transparent integer wrappers so carrying a typed key costs the same storage as carrying its raw value.**

- **Types.** `SnowflakeId32/64<TS, WK, SQ>` and `MixedId32/64<TS, WK, SQ>` are `#[repr(transparent)]` wrappers around `u32` or `u64`. Each exposes const `from_raw` and `raw` with the corresponding primitive. Construction from raw bits skips layout validation.
- **Accessors.** Packed wrappers expose const `tick`, `worker`, `sequence`, and `unpack` returning their unsigned primitive or its triple. `mixed` returns the matching mixed wrapper and `unmix` returns the packed wrapper. Numeric conversions retain raw bits.
- **Text.** `to_hex`, `to_base62`, and `to_base36` apply the numeric text codec to the raw value widened to `u64`.
- **Memory and performance.** Storage is exactly 4 or 8 bytes with primitive alignment. Extraction, wrapping, and mixing are O(1), allocate no memory, and work without `std`. Each mix or unmix is one wrapping multiply at the source level.

