---
spec_id: NID-05
title: Numeric text codecs
crate: nexus-id
status: Draft
version: 0.1.0
satisfies:
  - src/encode.rs
  - src/parse.rs
  - src/types.rs
verified_by:
  - src/parse.rs (unit tests)
  - tests/lifecycle.rs
---

# NID-05 — Numeric text codecs

**The numeric text codecs represent one unsigned 64-bit number in an exact number of ASCII characters.**

## Layer A: Language-agnostic contract

**The contract defines the values and observable behavior required of an implementation.**

### 1. Purpose & scope

**The numeric text codecs represent one unsigned 64-bit number in an exact number of ASCII characters.**

### 2. Domain model & invariants

**Every operation uses the same value model and representation limits.**

#### 2.1 Definitions

**These terms identify the inputs, stored values, and outputs.**

- **Base.** The number of available digit values.
- **Digit alphabet.** An ordered list of characters whose zero-based positions are their digit values.
- **Canonical form.** The exact fixed-width output produced by encoding a number.

#### 2.2 Invariants

**These constraints determine which values and layouts the contract supports.**

| Req ID | Condition | Invariant |
| --- | --- | --- |
| NT-L01 | Numeric range | The represented integer is between 0 and 2⁶⁴ − 1 inclusive. |
| NT-L02 | Text width | Hex uses 16 ASCII bytes, Base62 uses 11, and Base36 uses 13. |
| NT-L03 | Leading zeros | Encoding emits all positions, including zeros to the left of the first significant digit. |

### 3. Operations & state transitions

**Encoding emits a padded fixed-width string, and checked decoding rejects invalid text and values outside the integer range.**

| Type | Base | Width | Alphabet in digit order |
| --- | ---: | ---: | --- |
| HexId64 | 16 | 16 | `0123456789abcdef` |
| Base62Id | 62 | 11 | `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz` |
| Base36Id | 36 | 13 | `0123456789abcdefghijklmnopqrstuvwxyz` |

- **NT-01 Encode.** Starting at the rightmost position, emit the alphabet entry for the remainder on division by the base. Replace the input with the quotient. Repeat for the full width, which naturally pads with leading zeros.
- **NT-02 Decode.** Check exact input byte length. Read left to right, accumulating `value × base + digit`. Hex and Base36 accept either letter case. Base62 assigns different digit values to uppercase and lowercase. Reject bytes outside the accepted alphabet and report their byte offset. Reject any value above 2⁶⁴ − 1.
- **NT-03 Canonical form.** On parse success, return the canonical encoding of the decoded value. Use these types to transmit existing numeric IDs. They do not issue IDs.

### 4. Acceptance criteria (Gherkin)

**Each scenario links its expected result to the rules it exercises.**

```gherkin
Feature: Numeric text codecs

  Scenario: Encode a small value at fixed width (NT-01)
    Given the unsigned integer 35
    When it is encoded as Base62 and Base36
    Then the results are 0000000000Z and 000000000000z

  Scenario: Apply the selected alphabet's case rules (NT-02, NT-03)
    Given the Base36 input 000000000000Z and the Base62 input 0000000000z
    When each input is parsed in its respective base
    Then Base36 stores 000000000000z and decodes to 35
    And Base62 decodes to 61

  Scenario: Reject a value wider than the backing integer (NT-02)
    Given the Base36 input zzzzzzzzzzzzz
    When it is parsed
    Then the parser reports overflow

  Scenario: Encode the largest unsigned 64-bit number (NT-01)
    Given the integer 18446744073709551615
    When it is encoded as hex
    Then the text is ffffffffffffffff
```

## Layer B: Rust target binding

**The Rust binding specifies the public API, resource guarantees, and phase of enforcement.**

### 1. Public signatures & attributes

**Use the checked parser for incoming strings and the infallible decoder on an already validated value.**

- **Signatures.** Each type has `const CAP: usize = 16`, `encode(value: u64) -> Self`, `decode(&self) -> u64`, `as_str(&self) -> &str`, and `as_bytes(&self) -> &[u8]`. The encoder requires CAP ≥ 16 even for shorter output. `parse(&str)` and `FromStr` use `ParseError` for hex and `DecodeError` for Base62 and Base36.
- **Diagnostics.** Errors include `InvalidLength { expected, got }` and `InvalidChar { position, byte }`. Base62 and Base36 also return `Overflow`. Validation reports the failure encountered while decoding, so use inputs with one fault when asserting a particular diagnostic.

### 2. Memory & performance guarantees

**Each codec uses fixed-width text and requires no heap allocation.**

Forms use capacity-sized inline ASCII buffers with no heap allocation and support builds without `std`. Work is bounded by the fixed digits. The scalar division algorithm and optimized implementations must agree on the output for every input. Hex may use platform-specific vector instructions. No cycle bound is part of the API.

### 3. Compile-time vs. runtime boundary

**The enforcement phase determines whether an invalid input is rejected by Rust, by the API, or by the caller.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| NT-L02 | Encoder capacity | Compile time | All three encoders assert CAP ≥ 16. |
| NT-L02, NT-02 | Input byte length or alphabet mismatch | Runtime | Return length or character diagnostics. |
| NT-L01, NT-02 | Base36 or Base62 arithmetic exceeds `u64` | Runtime | Checked multiply and add return `DecodeError::Overflow`. |
| NT-03 | Canonical spelling | Runtime | Encode the decoded integer with the selected alphabet. |
