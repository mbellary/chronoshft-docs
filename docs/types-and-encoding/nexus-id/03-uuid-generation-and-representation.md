---
spec_id: NID-03
title: UUID generation and representation
crate: nexus-id
status: Draft
version: 0.1.0
satisfies:
  - src/uuid/
verified_by:
  - src/uuid/v4.rs (unit tests)
  - src/uuid/v7.rs (unit tests)
  - tests/lifecycle.rs
---

# NID-03 — UUID generation and representation

**UUID v4 fills a 128-bit value from a pseudorandom stream, while UUID v7 puts milliseconds and a sequence at the front.**

## Layer A: Language-agnostic contract

**The contract defines the values and observable behavior required of an implementation.**

### 1. Purpose & scope

**UUID v4 fills a 128-bit value from a pseudorandom stream, while UUID v7 puts milliseconds and a sequence at the front.**

### 2. Domain model & invariants

**Every operation uses the same value model and representation limits.**

#### 2.1 Definitions

**These terms identify the inputs, stored values, and outputs.**

- **UUID value.** A 128-bit integer split into high and low unsigned 64-bit halves.
- **Version and variant.** Bit fields identifying the UUID generation and layout conventions.
- **Monotonic origin.** A reference clock sample from which elapsed durations are measured.
- **Unix millisecond base.** The Unix timestamp associated with that origin.

#### 2.2 Invariants

**These constraints determine which values and layouts the contract supports.**

| Req ID | Condition | Invariant |
| --- | --- | --- |
| UUID-L01 | Generated layouts | Version is high-half bits 15–12. Variant is low-half bits 63–62 and equals binary 10. |
| UUID-L02 | Ordered generation domain | For v7 ordering, use nondecreasing samples and computed timestamps below 2⁴⁸. |
| UUID-L03 | Representation size | Dashed text has 36 bytes, compact text has 32, and binary has 16. |

### 3. Operations & state transitions

**Generation controls the version and variant bits, while representation methods preserve any 128-bit input.**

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

### 4. Acceptance criteria (Gherkin)

**Each scenario links its expected result to the rules it exercises.**

```gherkin
Feature: UUID generation and representation

  Scenario: Normalize dashed hexadecimal (UUID-05)
    Given the input 01234567-89AB-CDEF-FEDC-BA9876543210
    When dashed text is parsed
    Then the stored text is 01234567-89ab-cdef-fedc-ba9876543210

  Scenario: Reject badly placed separators (UUID-05)
    Given a 36-byte input with a hexadecimal digit at byte offset 8
    When dashed text is parsed
    Then the parser reports a structural format error

  Scenario: Reverse the full binary value (UUID-06)
    Given high half 0x0123456789ABCDEF and low half 0xFEDCBA9876543210
    When the UUID is written in both byte orders
    Then big-endian begins with 01 23 and little-endian begins with 10 32

  Scenario: Exhaust a millisecond (UUID-03, UUID-04)
    Given a new v7 generator and an in-range timestamp
    When 4097 IDs are requested in the same millisecond
    Then sequences 0 through 4095 are returned before exhaustion
    And the first ID in the next millisecond has sequence 0
```

## Layer B: Rust target binding

**The Rust binding specifies the public API, resource guarantees, and phase of enforcement.**

### 1. Public signatures & attributes

**Keep raw generation and conversion separate when the caller needs binary output.**

- **Generators.** With `std`, `UuidV4::new(seed: u64)` and `from_entropy()` construct a generator. `next_raw`, `next`, and `next_compact` take `&mut self` and return `(u64, u64)`, `Uuid`, or `UuidCompact`. `UuidV7::new(epoch: Instant, unix_base_ms: u64, seed: u64)` and `from_entropy(epoch, unix_base_ms)` configure time. Its corresponding methods add `now: Instant` and return `Result<_, SequenceExhausted>` with `tick` and `max_sequence`. Entropy constructors read eight OS-provided bytes as a little-endian seed and panic on entropy failure.
- **Representations.** `Uuid<CAP = 40>` and `UuidCompact<CAP = 32>` wrap inline ASCII. `from_raw(hi, lo)`, `to_raw()`, `nil()`, `is_nil()`, `as_str()`, `as_bytes()`, and `to_be_bytes()/to_le_bytes()` expose the corresponding representations. `to_compact()` and `to_dashed()` convert to default-capacity types. Dashed `version()` reads high bits 15–12. Its `timestamp_millis()` returns the high 48 bits for version 7 and `None` otherwise.
- **Validation.** `parse(&str)` and `FromStr` report `InvalidLength { expected, got }` before decoding. Dashed parsing reports `UuidParseError::InvalidFormat` for misplaced required separators before inspecting digits. Bad digits return `InvalidChar { position, byte }` where position is a byte offset in the supplied form. Compact parsing uses `ParseError`. `TryFrom<&[u8]>` means canonical binary input. Unchecked endian constructors require a slice at least 16 readable bytes long and read the first 16.

### 2. Memory & performance guarantees

**UUID generation and conversion use fixed-width values and inline storage without heap allocation.**

Generation and conversion are O(1) for fixed formats and allocate no heap memory. Raw halves carry 16 bytes of data. The dashed encoder requires CAP ≥ 40 and the compact encoder requires CAP ≥ 32. Construction and repeated generation have separate costs. Platform hex acceleration may change cycle counts without changing encoded values. Representation APIs work without `std`.

### 3. Compile-time vs. runtime boundary

**The enforcement phase determines whether an invalid input is rejected by Rust, by the API, or by the caller.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| UUID-L03 | ASCII buffer capacity | Compile time | The dashed encoder requires CAP ≥ 40 and the compact encoder CAP ≥ 32. |
| UUID-01–UUID-04 | Generator availability | Compile time | The generators require the `std` feature. |
| UUID-L02 | Ordered time input | Caller | Supply nondecreasing samples and keep the computed timestamp in range. |
| UUID-03 | Sequence reaches 4095 | Runtime | Return `SequenceExhausted` on the next call at that timestamp. |
| UUID-05, UUID-06 | Text syntax or binary length | Runtime | Checked constructors return the applicable parse error. |
| UUID-06 | Slice passed to unchecked binary constructors | Caller | Supply at least 16 readable bytes. |
