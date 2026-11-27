The simplest way to understand them is to focus on **different versions of the same data format**.

Suppose you have:

- **Version 1** of your application
- **Version 2** of your application

and they exchange messages.

---

# Backward Compatibility

> **A newer version can understand data produced by an older version.**

```text
Old Data  ──────────→  New Application
   v1                       v2

                     Can understand it
                          ✓
```

### Example

Version 1 has:

```json
{
  "name": "Hamed",
  "age": 25
}
```

Version 2 adds a new field:

```json
{
  "name": "Hamed",
  "age": 25,
  "email": "hamed@example.com"
}
```

The new application can still read the old data:

```text
New Application
      ↓
Receives old data without "email"
      ↓
Uses default/null value
      ↓
Works correctly
```

This is **backward compatibility**.

### Simple meaning

> **New software understands old data.**

---

# Forward Compatibility

> **An older version can handle data produced by a newer version.**

```text
New Data  ──────────→  Old Application
   v2                       v1

                     Can handle it
                          ✓
```

Using the same example:

Version 2 sends:

```json
{
  "name": "Hamed",
  "age": 25,
  "email": "hamed@example.com"
}
```

Version 1 only knows:

```text
name
age
```

For forward compatibility, Version 1 should ideally do:

```text
Unknown field: email
        ↓
Ignore it
        ↓
Continue processing name and age
```

So:

> **Old software can handle newer data, usually by ignoring information it doesn't understand.**

---

# The Core Difference

```text
Backward Compatibility

New Reader ← Old Data

New software understands old data.
```

```text
Forward Compatibility

Old Reader ← New Data

Old software handles new data.
```

Or remember:

| Compatibility | Direction |
|---|---|
| Backward | New system understands old data |
| Forward | Old system handles new data |

---

# Why Is This Important?

Imagine a distributed system where you have 100 servers.

Today:

```text
Server A → Version 1
Server B → Version 1
Server C → Version 1
...
```

You cannot necessarily upgrade all of them at exactly the same time.

During deployment:

```text
Server A → Version 2
Server B → Version 1
Server C → Version 1
Server D → Version 2
```

Now old and new servers communicate.

You need compatibility between versions.

This is called:

> **Schema evolution**

The schema changes over time, but different versions still need to work together.

---

# Protocol Buffers

Protocol Buffers (Protobuf) is designed with schema evolution in mind.

Suppose Version 1:

```protobuf
message User {
  string name = 1;
  int32 age = 2;
}
```

Version 2 adds:

```protobuf
message User {
  string name = 1;
  int32 age = 2;
  string email = 3;
}
```

The numbers are extremely important:

```text
name   → 1
age    → 2
email  → 3
```

These are **field tags**.

When Protobuf serializes data, it uses these field numbers.

---

## Protobuf Backward Compatibility

New application:

```protobuf
message User {
  string name = 1;
  int32 age = 2;
  string email = 3;
}
```

Old data only contains:

```text
1 → Hamed
2 → 25
```

The new application understands fields 1 and 2.

It simply sees:

```text
email → missing
```

So it can use a default value or treat it as absent.

```text
Old Data → New Schema
               ↓
        Understand known fields
               ↓
          Missing new field
               ↓
              OK
```

This gives backward compatibility.

---

## Protobuf Forward Compatibility

Now Version 2 sends:

```text
1 → Hamed
2 → 25
3 → hamed@example.com
```

But Version 1 only knows:

```text
1 → name
2 → age
```

What happens to field:

```text
3 → email
```

The old application treats it as an unknown field and can skip/ignore it.

```text
New Data
    ↓
Old Application
    ↓
Field 1 ✓
Field 2 ✓
Field 3 = Unknown
    ↓
Ignore
    ↓
Works
```

This gives forward compatibility.

---

# Important Protobuf Rule

Once you use a field number:

```protobuf
string name = 1;
```

you should **never reuse that number for a different meaning**.

Bad:

### Version 1

```protobuf
string name = 1;
```

### Version 2

```protobuf
int32 age = 1;
```

Old and new applications will interpret field `1` differently.

That's dangerous.

So Protobuf relies heavily on stable field numbers.

---

# Apache Avro

Avro works differently.

Instead of using field tags embedded with each value like Protobuf, Avro typically relies on schemas for interpretation.

You have:

```text
Writer Schema
      ↓
Serialized Data
      ↓
Reader Schema
```

When reading data, Avro compares:

```text
Writer's Schema
        ↓
Reader's Schema
```

This is the key to Avro compatibility.

---

# Avro Example

Version 1 schema:

```json
{
  "type": "record",
  "name": "User",
  "fields": [
    {
      "name": "name",
      "type": "string"
    },
    {
      "name": "age",
      "type": "int"
    }
  ]
}
```

Version 2 adds:

```json
{
  "name": "email",
  "type": "string",
  "default": ""
}
```

The new schema becomes:

```json
{
  "type": "record",
  "name": "User",
  "fields": [
    {
      "name": "name",
      "type": "string"
    },
    {
      "name": "age",
      "type": "int"
    },
    {
      "name": "email",
      "type": "string",
      "default": ""
    }
  ]
}
```

---

# Avro Backward Compatibility

Old data:

```text
Writer Schema V1:

name
age
```

New application:

```text
Reader Schema V2:

name
age
email (default = "")
```

The old data doesn't have:

```text
email
```

But the new schema says:

```text
default = ""
```

So Avro does:

```text
Old Data
    ↓
New Reader
    ↓
name = Hamed
age = 25
email = ""
```

It works.

This is **backward compatibility**.

### Important rule:

When adding a field that older data doesn't have, provide a **default value**.

---

# Avro Forward Compatibility

Suppose new data has:

```text
name
age
email
```

but the old application only knows:

```text
name
age
```

The old reader can ignore the `email` field.

```text
New Data
    ↓
Old Reader
    ↓
Read name
Read age
Ignore email
```

This provides forward compatibility.

---

# Main Difference: Protobuf vs Avro

This is the most important architectural difference.

## Protocol Buffers

The binary data contains field tags.

```text
Data:

Field 1 → Hamed
Field 2 → 25
Field 3 → hamed@example.com
```

The application knows how to interpret them using the `.proto` schema.

Unknown fields can be identified by their field number.

---

## Avro

The binary data is more compact because the field names/tags are not repeatedly stored with every record.

The reader relies on schemas:

```text
Writer Schema
      +
Serialized Data
      +
Reader Schema
```

So Avro resolves differences between schemas.

---

# Comparison

| Feature | Protocol Buffers | Avro |
|---|---|---|
| Schema format | `.proto` | JSON schema |
| Field identity | Field numbers | Field names |
| Reader/writer schemas | Schema defines field tags | Both schemas used for resolution |
| Adding fields | Add new field number | Add field with default |
| Removing fields | Don't reuse field number | Consider schema compatibility |
| Unknown fields | Can be skipped | Resolved through schemas |
| Binary size | Compact | Very compact |
| Common usage | APIs/RPC, microservices | Data pipelines, Kafka, storage |

---

# The Most Important Part

Imagine this situation:

```text
Producer V1 ──┐
              │
              ↓
           Kafka
              ↑
              │
Consumer V2 ──┘
```

Producer V1 sends:

```text
name
age
```

Consumer V2 expects:

```text
name
age
email
```

For this to work, the new consumer must handle the missing `email`.

This is:

```text
BACKWARD COMPATIBILITY
```

Now reverse it:

```text
Producer V2 ──┐
              │
              ↓
           Kafka
              ↑
              │
Consumer V1 ──┘
```

Producer V2 sends:

```text
name
age
email
```

Consumer V1 only understands:

```text
name
age
```

For this to work, the old consumer must ignore the unknown `email`.

This is:

```text
FORWARD COMPATIBILITY
```

---

# One Important Distinction

In practice, people can get confused because the words **forward** and **backward** depend on the perspective of compatibility between schema versions.

A useful rule from the **consumer/reader perspective** is:

```text
Backward compatibility:
New reader can read old data.

Forward compatibility:
Old reader can read new data.
```

That is the mental model I recommend remembering.

---

# Final Mental Model

```text
                 BACKWARD
              Old → New

Old Data
   ↓
New Reader
   ↓
Works ✓
```

```text
                  FORWARD
               New → Old

New Data
   ↓
Old Reader
   ↓
Works ✓
```

And for the technologies:

```text
Protocol Buffers:
Compatibility mainly relies on stable field numbers
and safely handling unknown fields.


Avro:
Compatibility relies on resolving differences between
the writer's schema and the reader's schema.
```

### One-sentence summary

> **Backward compatibility means new software can understand old data, while forward compatibility means old software can safely handle new data; Protobuf achieves this mainly through stable field numbers, while Avro uses writer and reader schemas to resolve differences.**
