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
  - tests/lifecycle.rs
---

# NID-05 — Numeric text codecs

**The numeric text codecs represent one unsigned 64-bit number in an exact number of ASCII characters.**

## Layer A — Language-agnostic contract

**The numeric text codecs represent one unsigned 64-bit number in an exact number of ASCII characters.**

| Type | Base | Width | Alphabet in digit order |
| --- | ---: | ---: | --- |
| HexId64 | 16 | 16 | `0123456789abcdef` |
| Base62Id | 62 | 11 | `0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz` |
| Base36Id | 36 | 13 | `0123456789abcdefghijklmnopqrstuvwxyz` |

- **NT-01 Encode.** Starting at the rightmost position, emit the alphabet entry for the remainder on division by the base. Replace the input with the quotient. Repeat for the full width, which naturally pads with leading zeros.
- **NT-02 Decode.** Check exact input byte length. Read left to right, accumulating `value × base + digit`. Hex and Base36 accept either letter case. Base62 assigns different digit values to uppercase and lowercase. Reject bytes outside the accepted alphabet and report their byte offset. Reject any value above 2⁶⁴ − 1.
- **NT-03 Canonical form.** On parse success, return the canonical encoding of the decoded value. Use these types to transmit existing numeric IDs. They do not issue IDs.

### Acceptance criteria

**Verify zero padding, case handling, and rejection of values outside the integer range.**

| Input | Expected |
| --- | --- |
| Encode 35 in Base62 and Base36 | `0000000000Z` and `000000000000z` respectively. |
| Parse Base36 `000000000000Z` | Decode to 35 and store the lowercase form. |
| Parse Base62 `0000000000z` | Decode to 61. |
| Parse Base36 `zzzzzzzzzzzzz` | Return overflow. |
| Encode the unsigned 64-bit maximum as hex | `ffffffffffffffff`. |

## Layer B — Rust binding

**Use the checked parser for incoming strings and the infallible decoder on an already validated value.**

- **Signatures.** Each type has `const CAP: usize = 16`, `encode(value: u64) -> Self`, `decode(&self) -> u64`, `as_str(&self) -> &str`, and `as_bytes(&self) -> &[u8]`. The encoder requires CAP ≥ 16 even for shorter output. `parse(&str)` and `FromStr` use `ParseError` for hex and `DecodeError` for Base62 and Base36.
- **Diagnostics.** Errors include `InvalidLength { expected, got }` and `InvalidChar { position, byte }`. Base62 and Base36 also return `Overflow`. Validation reports the failure encountered while decoding, so use inputs with one fault when asserting a particular diagnostic.
- **Memory and performance.** Forms use capacity-sized inline ASCII buffers with no heap allocation and support builds without `std`. Work is bounded by the fixed digits. The scalar division algorithm and optimized implementations must agree on the output for every input. Hex may use platform-specific vector instructions. No cycle bound is part of the API.

