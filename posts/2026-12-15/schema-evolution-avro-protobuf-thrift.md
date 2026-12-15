---
title: "Schema Evolution in Avro, Protocol Buffers and Thrift"
source: https://martin.kleppmann.com/2012/12/05/schema-evolution-in-avro-protocol-buffers-thrift.html
author: Martin Kleppmann
company: Independent (later Cambridge University)
date_posted: 2012-12-05
date_digested: 2026-12-15
---

# Schema Evolution in Avro, Protocol Buffers and Thrift

## What's new to learn

1. **Field IDs decouple logical identity from physical position** — by assigning each field a stable integer tag, Protobuf and Thrift make field order irrelevant; a serialized message is a sparse map from tag to value, not a fixed-width struct.
2. **"Required" is a permanent commitment you cannot walk back** — at the scale of a live system, once old code that checks for a required field is deployed, that field can never safely be removed; every "required" is a loan against your future ability to evolve.
3. **Avro uses a writer/reader schema join** — unlike Protobuf, Avro stores no tags in the binary encoding at all; the decoder must do a field-name join between the writer's schema and the reader's schema, with defaults filling gaps — a fundamentally different point in the design space that prioritises compactness over self-sufficiency.

## Prerequisites

- Binary encoding basics: how structs are laid out in memory (C-style) and why that breaks when fields change.
- What a schema language is (IDL, JSON Schema, SQL `CREATE TABLE`) and why schemas exist.
- Rough idea of what Kafka, gRPC, or Hadoop stores — context for *why* forward/backward compatibility matters across service boundaries.
- Knowing that varint encoding packs small integers into one byte will help for the Protobuf section, but is not critical.

## The core idea

Every serialization format encodes two things: the *data* (the actual field values) and enough *identity information* to reconstruct the schema from the bytes. The key insight is that there are fundamentally two strategies:

**Tag-based (Protobuf, Thrift):** embed an integer tag alongside each value. The tag is a stable integer ID assigned in the `.proto` / `.thrift` schema and never changes. Old readers see an unknown tag and skip it; new readers see a missing tag and use a default. The binary format is a sequence of `(tag, type, value)` tuples — a dictionary with integer keys.

**Schema-coupled (Avro):** embed *no* identity information in the binary encoding. Values are packed sequentially in schema-defined order. The decoder is handed two schemas — the writer's and the reader's — and resolves them by matching fields on name. It's compact (no per-field overhead) but requires that both schemas be known at decode time.

The choice has deep consequences. Protobuf messages are self-sufficient: you can decode them knowing only your *own* schema (old readers skip unknown tags). Avro messages are not self-sufficient: you must also know the exact writer's schema used at encode time, which is why Kafka's Schema Registry exists.

## Mechanics

### Thrift BinaryProtocol and Protocol Buffers

A Protobuf field on the wire looks like:

```
field_number << 3 | wire_type   (1 byte if field_number < 16)
value bytes...
```

The first byte packs the field's tag number and its wire type (varint, 64-bit, length-delimited, 32-bit) together. For tag numbers 1–15 this fits in one byte; tags 16–2047 spill into two bytes (varint encoding). This is why high-traffic fields should have small tag numbers.

Schema evolution rules under this encoding:

| Change | Safe? | Why |
|--------|-------|-----|
| Add optional field | Yes | Old readers see unknown tag and skip |
| Remove optional field | Yes | Readers that expected it get the default value |
| Add required field | **Breaking** | Old code that wrote old data has no value → validation error |
| Remove required field | **Breaking** | Old readers that assert the field exists will reject new data |
| Rename a field | Yes | Tag, not name, is the wire identity |
| Change field tag | **Breaking** | Tag *is* the wire identity; old data maps to the wrong field |
| Widen int32 → int64 | Usually yes | Varint encoding is the same, old readers silently truncate on read-back if they still declare int32 |
| Change string → int | **Breaking** | Wire type changes, decoders will misparse |

The lesson about `required`: it creates a hidden coupling between *all* deployed versions of the reader and writer. At the scale of a 100-service deployment, old binary versions persist for weeks; removing a required field during that window breaks them. Google's internal guidance after several production incidents is to treat every Protobuf field as effectively optional in practice, and never use `required`.

Thrift has two binary protocols: `BinaryProtocol` (encodes field type as an enum byte + 2-byte field id) and `CompactProtocol` (delta-encodes field id against the previous one and packs type into a nibble). Otherwise the evolution semantics are the same as Protobuf.

### Avro

An Avro schema looks like:

```json
{
  "type": "record",
  "name": "Person",
  "fields": [
    {"name": "firstName", "type": "string"},
    {"name": "lastName",  "type": "string"},
    {"name": "age",       "type": ["null", "int"], "default": null}
  ]
}
```

The binary encoding for this record is simply three values packed back-to-back: a length-prefixed string for `firstName`, a length-prefixed string for `lastName`, and either a one-byte null indicator or a varint for `age`. No tags, no field names, no type bytes — 0 bytes of overhead per field.

**Schema resolution** is the magic that makes this safe. When reading data, the Avro library is given two schemas:

- The **writer's schema** — the exact schema used when the bytes were serialised.
- The **reader's schema** — the schema the current code declares.

The library does a full-outer-join on field names. For each field in the reader's schema:
- If the writer also had that field → decode and use it.
- If the writer didn't have that field → use the reader's declared `default` value (required for forward-compatible reads).

For each field in the writer's schema not in the reader's schema → decode and discard.

Evolution rules:

| Change | Safe? | Why |
|--------|-------|-----|
| Add field with default | Yes | Old data lacks it → default fills the gap |
| Add field without default | **Breaking** | Old data lacks it and there's no fallback |
| Remove field | Yes | Reader ignores the encoded value; writer schema still knows its type to decode-and-discard |
| Rename field | **Breaking** | Name is the identity; schema resolution can no longer match the field |
| Change type (compatible) | Conditional | Avro defines a small set of type promotions (int→long, float→double, etc.) |

The absence of numeric tags means you can never rename a field without a schema migration step. This is a sharper constraint than Protobuf, where names are documentation only.

**Schema registry** in practice: since you need the writer's schema to decode, it must be stored somewhere. Kafka's Confluent Schema Registry stores schemas by ID; each Avro message in a Kafka topic carries a 4-byte schema ID prefix. The registry acts as the coordination point that makes Avro's compactness safe at scale.

### Why Avro Still Exists

If Protobuf is more flexible, why use Avro at all?

1. **Compactness**: no per-field overhead (no tags, no type bytes) makes Avro 10–30% smaller on average for wide records with many fields.
2. **Dynamic schema**: Avro is schema-less from the writer's perspective — the writer emits the schema in a sidecar file (Avro container format) or registers it centrally. This makes it easier to generate schemas from database table definitions at runtime, which is why Kafka Connect and Hadoop HDFS use it heavily.
3. **Null safety**: Avro's union type `["null", "string"]` makes nullability explicit in the type system, which Protobuf 2 didn't enforce (all fields are implicitly nullable-via-default).

## Where it breaks

**Kleppmann's post does not cover:**

- **Nested schema evolution**: if a field's type is itself a record, nested schema changes must also be validated for compatibility. Avro handles this recursively; Protobuf does too (messages as types), but the same rules apply throughout.
- **Enums**: adding enum values is forwards-compatible only if old code doesn't switch on them exhaustively. Protobuf preserves unknown enum values as integers; Avro does not (unknown values fail schema resolution).
- **Maps and arrays**: changing the value type of a map is a compatible change only if the type change itself is compatible.
- **Performance of schema resolution**: Avro schema matching at runtime is O(fields × depth) per record. For high-throughput analytics pipelines, this is typically pre-compiled into a schema-specific decoder, but generic decoders pay it on every record.
- **Multi-writer topics**: if a Kafka topic receives data from writers using different schema versions simultaneously, you need schema compatibility checking in the registry to prevent poison records. Confluent's registry supports four compatibility levels: BACKWARD, FORWARD, FULL, and NONE.

## Why it works

The underlying principle is that **identity must be explicit, not positional**.

A C struct is implicitly positional: `int age` at offset 8 is field number two not because it *says* so, but because it *happens to come second*. If you remove the first field, offset 8 now holds something else. This is why C structs without padding rules cannot be versioned across releases.

Protobuf replaced position with an explicit integer tag. That single change made the encoding a **sparse map from integer keys to values**. And sparse maps are trivially evolvable: adding a key means old readers skip it, removing a key means readers use defaults. The same design is behind HTTP headers (name:value pairs), SQL tables (columns with names), and DNS resource records (type tags): any protocol designed for longevity names its fields explicitly rather than relying on position.

Avro pushed one step further: by removing identity from the encoding entirely and externalising it into schemas, it optimised for the case where the schema is *always known* (data-at-rest in a Hadoop cluster, messages on a Kafka topic with a registry). The tradeoff is that the schema becomes a first-class runtime dependency rather than a documentation artefact.

**The "X is just Y" insight**: a Protobuf message is a JSON object with integer keys. Schema evolution = designing a dictionary whose keys will outlive many versions of the code that wrote them. The rule "never reuse a tag number" is the same as "never reuse a column name after DROP COLUMN": even though the value is gone, the key is in old data you might still need to read.

A secondary insight: **"required" is incompatible with any system that evolves across time**. Required fields impose a synchronisation point: all writers must set them, all readers must find them. At scale, this is equivalent to requiring a coordinated upgrade of every service simultaneously before the field can be removed. The same reasoning explains why REST API designers avoid mandatory query parameters, why Kubernetes makes most fields optional in its API objects, and why Go's zero-value principle (every type has a usable zero value) enables idiomatic optional-field semantics without nullable pointers.

## Going deeper

1. **"Designing Data-Intensive Applications" Chapter 4** (Kleppmann, 2017) — this blog post became Chapter 4, which extends the analysis to JSON, Thrift, MessagePack, and covers dataflow modes (databases, services, message queues) and their evolution requirements. The definitive written treatment.

2. **Confluent Schema Registry docs — Compatibility types** (docs.confluent.io) — the operational reference for `BACKWARD`, `FORWARD`, `FULL`, and `TRANSITIVE` compatibility checking, with concrete examples of what breaks each. Essential reading before deploying Avro or Protobuf to Kafka in production.

3. **"Protobuf Best Practices" (Google's internal guide, excerpts in proto style guides)** — covers field number reservations, deprecation conventions, and how to safely evolve proto3 schemas in practice; the canonical counterpart to this post's theoretical treatment.
