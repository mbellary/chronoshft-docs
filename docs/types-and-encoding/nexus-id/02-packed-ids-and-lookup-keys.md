---
spec_id: NID-02
title: Packed IDs and lookup keys
crate: nexus-id
status: Draft
version: 0.1.0
satisfies:
  - src/snowflake_id.rs
verified_by:
  - src/snowflake_id.rs (unit tests)
  - tests/lifecycle.rs
---

# NID-02 — Packed IDs and lookup keys

**A typed packed ID preserves the original integer, and a mixed key gives it a reversible form for an identity hasher.**

## Layer A: Language-agnostic contract

**The contract defines the values and observable behavior required of an implementation.**

### 1. Purpose & scope

**A typed packed ID preserves the original integer, and a mixed key gives it a reversible form for an identity hasher.**

### 2. Domain model & invariants

**Every operation uses the same value model and representation limits.**

#### 2.1 Definitions

**These terms identify the inputs, stored values, and outputs.**

- **Packed value.** An unsigned 32- or 64-bit integer with tick, worker, and sequence fields.
- **Mixed value.** A reversible transformation of the packed integer for lookup tables that use key bits directly.
- **Identity hasher.** A hasher that uses an integer as its hash without scrambling its bits.

#### 2.2 Invariants

**These constraints determine which values and layouts the contract supports.**

| Req ID | Condition | Invariant |
| --- | --- | --- |
| PK-L01 | Field layout | T ≥ 1, S ≥ 1, K ≥ 0, and T + K + S ≤ W. |
| PK-L02 | Representation | A packed or mixed value occupies exactly one W-bit unsigned integer. |
| PK-L03 | Reversibility | Multiplier multiplied by inverse is congruent to 1 modulo 2ᵂ. |

### 3. Operations & state transitions

**Field access uses the layout widths, while mix and unmix operate on the entire integer.**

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

### 4. Acceptance criteria (Gherkin)

**Each scenario links its expected result to the rules it exercises.**

```gherkin
Feature: Packed IDs and lookup keys

  Scenario: Read a packed ID (PK-01, PK-02)
    Given the raw value 28 with tick, worker, and sequence widths 4, 2, and 1
    When the packed value is unpacked
    Then the result is tick 3, worker 2, and sequence 0

  Scenario Outline: Mix and recover a packed ID (PK-03)
    Given an unsigned <width>-bit raw value <raw>
    When the value is mixed and then unmixed
    Then the recovered raw value equals <raw>

    Examples:
      | width | raw                  |
      | 32    | 0                    |
      | 32    | 1                    |
      | 32    | 4294967295           |
      | 64    | 0                    |
      | 64    | 1                    |
      | 64    | 18446744073709551615 |
```

## Layer B: Rust target binding

**The Rust binding specifies the public API, resource guarantees, and phase of enforcement.**

### 1. Public signatures & attributes

**Use transparent integer wrappers so carrying a typed key costs the same storage as carrying its raw value.**

- **Types.** `SnowflakeId32/64<TS, WK, SQ>` and `MixedId32/64<TS, WK, SQ>` are `#[repr(transparent)]` wrappers around `u32` or `u64`. Each exposes const `from_raw` and `raw` with the corresponding primitive. Construction from raw bits skips layout validation.
- **Accessors.** Packed wrappers expose const `tick`, `worker`, `sequence`, and `unpack` returning their unsigned primitive or its triple. `mixed` returns the matching mixed wrapper and `unmix` returns the packed wrapper. Numeric conversions retain raw bits.
- **Text.** `to_hex`, `to_base62`, and `to_base36` apply the numeric text codec to the raw value widened to `u64`.

### 2. Memory & performance guarantees

**Each wrapper has the size and alignment of its backing integer.**

Storage is exactly 4 or 8 bytes with primitive alignment. Extraction, wrapping, and mixing are O(1), allocate no memory, and work without `std`. Each mix or unmix is one wrapping multiply at the source level.

### 3. Compile-time vs. runtime boundary

**The enforcement phase determines whether an invalid input is rejected by Rust, by the API, or by the caller.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| PK-L01 | Layout fits the selected width | Caller or compile time | Obtain values from a checked generator or select valid widths when wrapping raw bits. Const shifts must fit their operand widths. |
| PK-01, PK-02 | Wrap or read fields | Runtime or const evaluation | Raw wrapping accepts every integer bit pattern. Accessors use constant shifts and masks. |
| PK-03 | Preserve low W product bits | Runtime or const evaluation | Use `wrapping_mul` at the wrapper's integer width. |
| PK-04 | Preserve packed ordering | Caller | Compare packed values when order matters. |
