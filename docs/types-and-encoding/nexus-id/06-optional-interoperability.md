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
  - Feature-gated module tests
---

# NID-06 — Optional interoperability

**Optional interoperability preserves an ID across a serializer, an external UUID type, or a caller-provided byte buffer.**

## Layer A — Language-agnostic contract

**Optional interoperability preserves an ID across a serializer, an external UUID type, or a caller-provided byte buffer.**

| Rule | Boundary | Required result |
| --- | --- | --- |
| IO-01 | Text ID serialization | Emit its current text as a string. Read by passing the input string to the corresponding checked parser. Report parse failure as a deserializer error. |
| IO-02 | Numeric ID serialization | Emit the raw unsigned integer at the width of the wrapper. Read the corresponding integer and wrap it as-is. Transmit the layout and whether a key is mixed through the surrounding schema. |
| IO-03 | External UUID conversion | Transfer all 128 bits in both directions using canonical big-endian bytes. Converting to the text-backed value emits canonical lowercase ASCII. |
| IO-04 | Byte-buffer writes | Append exactly 16 bytes for UUID, compact UUID, or ULID, and exactly 4 or 8 bytes for the corresponding packed Snowflake ID. In big-endian order emit the most significant byte first. In little-endian order reverse the full value. Preserve existing bytes before the appended data. |

Use an integer-preserving serialization format or schema for numeric IDs. A consumer that stores numbers as binary floating point may round a 64-bit integer. Ensure the destination has room for the entire value before writing when partial writes would violate a record boundary.

### Acceptance criteria

**Compare round trips by exact text or bits and check both byte orders.**

| Input | Expected |
| --- | --- |
| Packed 32-bit value `0x12345678` | Buffer receives `12 34 56 78` in big-endian or `78 56 34 12` in little-endian. |
| Mixed 64-bit value with every bit set | Integer serializer and deserializer preserve all 64 bits. |
| UUID with distinct high and low halves | Round trips through the external UUID type preserve both halves. |
| Serialized compact UUID with an invalid hex digit | Deserialization reports an error. |

## Layer B — Rust binding

**Enable each integration with its Cargo feature and supply the destination serializer or buffer.**

| Feature | Implementations |
| --- | --- |
| `serde` | `Serialize` and `Deserialize` use strings for default-capacity `Uuid`, `UuidCompact`, `Ulid`, `HexId64`, `Base62Id`, and `Base36Id`, and for any `TypeId<CAP>`. Packed and mixed Snowflake wrappers use `u32` or `u64`. |
| `uuid` | `From` in both directions between `uuid::Uuid` and the default-capacity `Uuid` and `UuidCompact`. |
| `bytes` | `put_to_be<B: bytes::BufMut>(&self, buf: &mut B)` and `put_to_le<B: bytes::BufMut>(&self, buf: &mut B)` on default-capacity `Uuid`, `UuidCompact`, and `Ulid`, plus the const-generic packed Snowflake wrappers. The methods return unit and inherit the buffer's capacity and failure behavior. |

The conversions perform O(1) work for fixed-width IDs. TypeID serialization and parsing scale with text length. The byte methods write fields directly and avoid a separate full-size output array. Serializer and buffer implementations govern allocation, growth, and capacity failures.

