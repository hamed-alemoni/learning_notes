# Understanding SSTables (Sorted String Tables)

## Overview

An **SSTable (Sorted String Table)** is one of the most important concepts in modern storage engines.

Many databases such as:

- Apache Cassandra
- RocksDB
- LevelDB
- Apache HBase

use SSTables internally to store data efficiently.

The core idea is simple:

> **An SSTable is an immutable file on disk that stores key-value pairs sorted by key.**

---

# Why Do We Need SSTables?

Imagine a simple key-value database.

```
apple  → 10
banana → 5
orange → 20
```

Now users keep updating values.

```
apple  → 15
banana → 8
orange → 25
```

One approach would be:

```
Read file

↓

Modify file

↓

Write file back
```

Every update rewrites the file.

Disk writes are slow, so this approach does not scale well.

---

# A Better Idea

Instead of constantly modifying files:

1. Store updates in memory.
2. Periodically write everything to disk.

```
Writes

↓

Memory

↓

Occasionally

↓

Disk
```

The file written to disk is an **SSTable**.

---

# What Does SSTable Mean?

SSTable stands for:

> **Sorted String Table**

Although the name contains **String**, it is historical.

Today:

- Keys can be strings, integers, UUIDs, etc.
- Values can be any data type.

The important word is:

> **Sorted**

---

# Example SSTable

Suppose the in-memory data is:

```
banana → 5

apple → 10

orange → 20

grape → 3
```

Before writing to disk, the keys are sorted.

```
apple  → 10

banana → 5

grape  → 3

orange → 20
```

The sorted data is written as an SSTable.

---

# Why Sort the Data?

Sorted data enables efficient searching.

Example:

```
apple

banana

grape

orange
```

Finding:

```
grape
```

does not require scanning the entire file.

The database can use:

- Binary search
- Sparse indexes
- Block indexes

Sorting greatly improves read performance.

---

# SSTables Are Immutable

One of the defining characteristics of an SSTable is that it is **immutable**.

Once written:

```
SSTable

↓

Read Only
```

The database never modifies it.

There are:

- No updates
- No overwrites
- No deletions

---

# How Are Updates Handled?

Suppose an SSTable contains:

```
apple  → 10

banana → 5
```

Now the user updates:

```
banana → 8
```

The database does **not** edit the existing SSTable.

Instead:

1. The update is written to memory.
2. Later, a new SSTable is created.

Now the storage looks like:

### SSTable 1

```
apple  → 10

banana → 5
```

### SSTable 2

```
banana → 8
```

When reading:

```
banana
```

the database checks the newest SSTable first.

The newest value wins.

---

# How Are Deletes Handled?

Deleting a key also avoids modifying existing SSTables.

Instead, the database writes a special marker called a:

> **Tombstone**

Example:

```
banana → TOMBSTONE
```

During a later cleanup process, both the old value and the tombstone can be removed permanently.

---

# Why Keep Multiple SSTables?

Instead of rewriting a large file:

```
Old File

↓

Rewrite Entire File
```

the database simply creates another SSTable.

```
SSTable 1

SSTable 2

SSTable 3
```

This makes writes much faster.

---

# Doesn't This Make Reads Slower?

Potentially, yes.

Suppose the database contains:

```
SSTable 1

SSTable 2

SSTable 3

SSTable 4
```

To find:

```
banana
```

the database may need to examine several SSTables.

To solve this problem, databases use **Compaction**.

---

# Compaction

Compaction periodically merges multiple SSTables into one larger SSTable.

Before compaction:

### SSTable 1

```
apple  → 10

banana → 5
```

### SSTable 2

```
banana → 8

grape → 3
```

After compaction:

### SSTable 3

```
apple  → 10

banana → 8

grape  → 3
```

Old SSTables are removed.

Benefits:

- Fewer files
- Faster reads
- Old values removed
- Tombstones cleaned up

---

# Write Path

The write process typically looks like this:

```
Client

↓

Write Request

↓

Write-Ahead Log (WAL)

↓

MemTable (Memory)

↓

MemTable becomes full

↓

Sort Data

↓

Write SSTable
```

Most writes occur in memory, making writes extremely fast.

---

# Read Path

Reading data follows this process:

```
Read Request

↓

MemTable

↓

Newest SSTable

↓

Older SSTables

↓

Return Latest Value
```

The newest version of a key always takes precedence.

---

# What Is the Write-Ahead Log (WAL)?

A common question is:

> What happens if the server crashes before the MemTable is written to disk?

Example:

```
Write

↓

Memory

↓

Power Failure
```

Everything in memory would be lost.

To prevent this, databases first record every operation in a **Write-Ahead Log (WAL)**.

```
Write

↓

Write-Ahead Log

↓

MemTable

↓

SSTable
```

If the system crashes:

1. Reload the WAL.
2. Rebuild the MemTable.
3. Continue normal operation.

The WAL provides durability.

---

# Databases That Use SSTables

Many modern storage engines are based on SSTables.

Examples:

- Apache Cassandra
- RocksDB
- LevelDB
- Apache HBase

Although implementation details differ, they all rely on the same core ideas:

- Write-Ahead Log (WAL)
- MemTable
- SSTables
- Compaction

---

# Mental Model

Imagine writing notes.

Instead of constantly erasing and rewriting the same notebook page:

```
Notebook

Erase

Rewrite

Erase

Rewrite
```

You simply write on new pages.

```
Page 1

Page 2

Page 3
```

Later, you organize all the pages into one clean notebook.

That organization step is **Compaction**.

---

# Complete SSTable Workflow

```
Client Write

↓

Write-Ahead Log (Durability)

↓

MemTable (In-Memory)

↓

Sort Keys

↓

Flush to Disk

↓

SSTable (Immutable)

↓

More SSTables

↓

Compaction

↓

New Larger SSTable
```

---

# Key Advantages

- Very fast writes
- Efficient reads because data is sorted
- Immutable files simplify concurrency
- Easy crash recovery using the WAL
- Scales well for write-heavy workloads

---

# Trade-Offs

| Advantage | Disadvantage |
|------------|--------------|
| Fast writes | Reads may need to check multiple SSTables |
| Immutable files | Requires periodic compaction |
| Efficient crash recovery | Compaction consumes CPU and disk I/O |
| Excellent for write-heavy workloads | Temporary duplicate data before compaction |

---

# Key Takeaways

- **SSTable** stands for **Sorted String Table**.
- It is an immutable, sorted file containing key-value pairs.
- New writes are first stored in an in-memory **MemTable**.
- When the MemTable fills, it is sorted and flushed to disk as an SSTable.
- Existing SSTables are never modified.
- Updates create newer versions of keys.
- Deletes create **tombstones**.
- Multiple SSTables are periodically merged through **Compaction**.
- A **Write-Ahead Log (WAL)** protects against crashes before data reaches disk.
- SSTables are a fundamental building block of modern LSM-tree storage engines.

---

# One-Sentence Summary

> **An SSTable is an immutable, sorted disk file used by LSM-tree databases to store key-value data efficiently, enabling fast writes through in-memory buffering and periodic compaction.**
