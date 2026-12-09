---
spec_id: NID-03
title: UUID generation and representation
crate: nexus-id
status: Draft
version: 0.1.0
satisfies:
  - src/uuid/
verified_by:
  - tests/lifecycle.rs
---

# NID-03 — UUID generation and representation

**UUID v4 fills a 128-bit value from a pseudorandom stream, while UUID v7 puts milliseconds and a sequence at the front.**

## Layer A — Language-agnostic contract

**UUID v4 fills a 128-bit value from a pseudorandom stream, while UUID v7 puts milliseconds and a sequence at the front.**

Represent the value as high and low unsigned 64-bit halves. Bit numbers in each half start with 0 at the least significant bit.

| Rule | Transformation |
| --- | --- |
| UUID-01 | Advance the 64-bit seed state by adding `0xa0761d6478bd642f` modulo 2⁶⁴. Multiply the new state by its XOR with `0xe7037ed1a0b428db` as unsigned 128-bit integers. XOR the two halves of the product to obtain one output word. |
| UUID-02 | For v4, draw two words in high-then-low order. Set high bits 15–12 to 4 and low bits 63–62 to binary 10. Preserve every other bit. |
| UUID-03 | For v7, add the whole milliseconds of elapsed time since the monotonic origin to the Unix millisecond base, using modulo 2⁶⁴ addition. Clamp a negative elapsed duration to zero. Initialize last time to 2⁶⁴ − 1 and sequence to 0. On a changed time set sequence to 0 and store the time. On equal time increment it, unless it already equals 4095. At 4095 return exhaustion without changing state or drawing randomness. |
| UUID-04 | For a successful v7 call, set high bits 63–16 to the low 48 timestamp bits, bits 15–12 to 7, and bits 11–0 to the sequence. Draw one word for the low half and set its top two bits to binary 10. |
| UUID-05 | Write 32 lowercase hex digits, most significant first. For dashed text insert separators after 8, 12, 16, and 20 digits. Parse exact byte lengths of 32 or 36, require the four dash positions for dashed input, and accept either hex case. Canonicalize output to lowercase. |
| UUID-06 | Binary big-endian form is the high half followed by the low half, each most significant byte first. Little-endian form reverses all 16 bytes. Checked binary constructors require exactly 16 bytes. |

A seed repeats the stream. Seed each independent generator separately. Use a cryptographically secure generator for secrets. Supply nondecreasing time samples with computed timestamps below 2⁴⁸ for v7 ordering. Parsing checks the representation and accepts arbitrary version and variant bits.

### Acceptance criteria

**Check formatting, whole-value byte reversal, and v7 capacity.**

| Input | Expected |
| --- | --- |
| Uppercase dashed `01234567-89AB-CDEF-FEDC-BA9876543210` | Canonical lowercase with halves `0x0123456789ABCDEF` and `0xFEDCBA9876543210`. |
| The same value | Big-endian bytes start with `01 23`. Little-endian bytes start with `10 32`. |
| 4,097 v7 calls in one millisecond after initialization | Sequences 0 through 4095, followed by exhaustion. A later valid millisecond starts at 0. |

## Layer B — Rust binding

**Keep raw generation and conversion separate when the caller needs binary output.**

- **Generators.** With `std`, `UuidV4::new(seed: u64)` and `from_entropy()` construct a generator. `next_raw`, `next`, and `next_compact` take `&mut self` and return `(u64, u64)`, `Uuid`, or `UuidCompact`. `UuidV7::new(epoch: Instant, unix_base_ms: u64, seed: u64)` and `from_entropy(epoch, unix_base_ms)` configure time. Its corresponding methods add `now: Instant` and return `Result<_, SequenceExhausted>` with `tick` and `max_sequence`. Entropy constructors read eight OS-provided bytes as a little-endian seed and panic on entropy failure.
- **Representations.** `Uuid<CAP = 40>` and `UuidCompact<CAP = 32>` wrap inline ASCII. `from_raw(hi, lo)`, `to_raw()`, `nil()`, `is_nil()`, `as_str()`, `as_bytes()`, and `to_be_bytes()/to_le_bytes()` expose the corresponding representations. `to_compact()` and `to_dashed()` convert to default-capacity types. Dashed `version()` reads high bits 15–12. Its `timestamp_millis()` returns the high 48 bits for version 7 and `None` otherwise.
- **Validation.** `parse(&str)` and `FromStr` report `InvalidLength { expected, got }` before decoding. Dashed parsing reports `UuidParseError::InvalidFormat` for misplaced required separators before inspecting digits. Bad digits return `InvalidChar { position, byte }` where position is a byte offset in the supplied form. Compact parsing uses `ParseError`. `TryFrom<&[u8]>` means canonical binary input. Unchecked endian constructors require a slice at least 16 readable bytes long and read the first 16.
- **Memory and performance.** Generation and conversion are O(1) for fixed formats and allocate no heap memory. Raw halves carry 16 bytes of data. The dashed encoder requires CAP ≥ 40 and the compact encoder requires CAP ≥ 32. Construction and repeated generation have separate costs. Platform hex acceleration may change cycle counts without changing encoded values. Representation APIs work without `std`.

