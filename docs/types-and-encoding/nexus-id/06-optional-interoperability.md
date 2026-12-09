---
spec_id: NID-06
title: Optional interoperability
crate: nexus-id
status: Draft
version: 0.1.0
satisfies:
  - src/serde_impl.rs
  - src/uuid_impl.rs
  - src/bytes_impl.rs
verified_by:
  - src/serde_impl.rs (feature-gated unit tests)
  - src/uuid_impl.rs (feature-gated unit tests)
  - src/bytes_impl.rs (feature-gated unit tests)
---

# NID-06 — Optional interoperability

**Optional interoperability preserves an ID across a serializer, an external UUID type, or a caller-provided byte buffer.**

## Layer A: Language-agnostic contract

**The contract defines the values and observable behavior required of an implementation.**

### 1. Purpose & scope

**Optional interoperability preserves an ID across a serializer, an external UUID type, or a caller-provided byte buffer.**

### 2. Domain model & invariants

**Every operation uses the same value model and representation limits.**

#### 2.1 Definitions

**These terms identify the inputs, stored values, and outputs.**

- **Serializer.** An adapter that writes values into a file, message, or other external representation.
- **Canonical binary UUID.** Sixteen bytes with the most significant byte first.
- **Destination buffer.** Caller-provided writable storage with an existing prefix and space for appended bytes.

#### 2.2 Invariants

**These constraints determine which values and layouts the contract supports.**

| Req ID | Condition | Invariant |
| --- | --- | --- |
| IO-L01 | Text versus integer | Text-backed IDs use strings. Packed and mixed IDs use their unsigned primitive width. |
| IO-L02 | UUID conversion | All 128 bits survive conversion in either direction. |
| IO-L03 | Binary width | UUID, compact UUID, and ULID use 16 bytes. Packed Snowflake IDs use 4 or 8. |
| IO-L04 | Byte order | Little-endian output reverses the complete big-endian value. |

### 3. Operations & state transitions

**Each adapter transfers the value through the destination's string, unsigned integer, or ordered byte representation.**

| Rule | Boundary | Required result |
| --- | --- | --- |
| IO-01 | Text ID serialization | Emit its current text as a string. Read by passing the input string to the corresponding checked parser. Report parse failure as a deserializer error. |
| IO-02 | Numeric ID serialization | Emit the raw unsigned integer at the width of the wrapper. Read the corresponding integer and wrap it as-is. Transmit the layout and whether a key is mixed through the surrounding schema. |
| IO-03 | External UUID conversion | Transfer all 128 bits in both directions using canonical big-endian bytes. Converting to the text-backed value emits canonical lowercase ASCII. |
| IO-04 | Byte-buffer writes | Append exactly 16 bytes for UUID, compact UUID, or ULID, and exactly 4 or 8 bytes for the corresponding packed Snowflake ID. In big-endian order emit the most significant byte first. In little-endian order reverse the full value. Preserve existing bytes before the appended data. |

Use an integer-preserving serialization format or schema for numeric IDs. A consumer that stores numbers as binary floating point may round a 64-bit integer. Ensure the destination has room for the entire value before writing when partial writes would violate a record boundary.

### 4. Acceptance criteria (Gherkin)

**Each scenario links its expected result to the rules it exercises.**

```gherkin
Feature: Optional interoperability

  Scenario: Append a packed ID in either byte order (IO-04)
    Given a packed 32-bit value 0x12345678 and a buffer containing AA
    When the value is appended in big-endian order
    Then the buffer is AA 12 34 56 78
    When the same value is appended to a fresh AA buffer in little-endian order
    Then the buffer is AA 78 56 34 12

  Scenario: Preserve the complete integer (IO-02)
    Given a mixed 64-bit ID with raw value 18446744073709551615
    When it is serialized and deserialized as an unsigned 64-bit integer
    Then the raw value remains 18446744073709551615

  Scenario: Preserve UUID bits (IO-03)
    Given a UUID with distinct high and low halves
    When it is converted to the external UUID type and back
    Then both halves retain their exact bits

  Scenario: Reject invalid serialized text (IO-01)
    Given a compact UUID string of 32 bytes beginning with g
    When it is deserialized
    Then deserialization fails with a parse error
```

## Layer B: Rust target binding

**The Rust binding specifies the public API, resource guarantees, and phase of enforcement.**

### 1. Public signatures & attributes

**Enable each integration with its Cargo feature and supply the destination serializer or buffer.**

| Feature | Implementations |
| --- | --- |
| `serde` | `Serialize` and `Deserialize` use strings for default-capacity `Uuid`, `UuidCompact`, `Ulid`, `HexId64`, `Base62Id`, and `Base36Id`, and for any `TypeId<CAP>`. Packed and mixed Snowflake wrappers use `u32` or `u64`. |
| `uuid` | `From` in both directions between `uuid::Uuid` and the default-capacity `Uuid` and `UuidCompact`. |
| `bytes` | `put_to_be<B: bytes::BufMut>(&self, buf: &mut B)` and `put_to_le<B: bytes::BufMut>(&self, buf: &mut B)` on default-capacity `Uuid`, `UuidCompact`, and `Ulid`, plus the const-generic packed Snowflake wrappers. The methods return unit and inherit the buffer's capacity and failure behavior. |

### 2. Memory & performance guarantees

**The adapters do bounded work for fixed-width IDs and leave buffer allocation to the destination.**

The conversions perform O(1) work for fixed-width IDs. TypeID serialization and parsing scale with text length. The byte methods write fields directly and avoid a separate full-size output array. Serializer and buffer implementations govern allocation, growth, and capacity failures.

### 3. Compile-time vs. runtime boundary

**The enforcement phase determines whether an invalid input is rejected by Rust, by the API, or by the caller.**

| Req ID | Condition | Enforcement phase | Mechanism |
| --- | --- | --- | --- |
| IO-01, IO-02 | Serde adapter availability | Compile time | Enable the `serde` Cargo feature. |
| IO-03 | External UUID conversion availability | Compile time | Enable the `uuid` Cargo feature. |
| IO-04 | Buffer writer availability | Compile time | Enable the `bytes` Cargo feature. |
| IO-01 | Malformed serialized text | Runtime | Invoke the checked parser and report its failure through the deserializer. |
| IO-02 | Integer precision and layout agreement | Caller | Preserve unsigned integer width and communicate layout and packed or mixed interpretation in the schema. |
| IO-04 | Destination capacity | Caller and runtime | Reserve complete output capacity when atomic record writes are needed. The destination governs write failure. |
