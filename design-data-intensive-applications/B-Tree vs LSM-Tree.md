
# B-Tree vs LSM-Tree

The biggest difference is **how they organize writes and maintain data**.

```text
B-Tree:

Write
  ↓
Find location
  ↓
Modify existing page
  ↓
Disk


LSM-Tree:

Write
  ↓
MemTable
  ↓
Immutable SSTable
  ↓
More SSTables
  ↓
Compaction
```

This difference affects **write performance, read performance, space usage, compaction, SSD behavior, and operational characteristics**.

---

# 1. First: What Are We Comparing?

Strictly speaking, the comparison is usually:

> **B-Tree-based storage engine vs LSM-Tree-based storage engine**

because a database can use either approach internally.

Examples of systems using B-Tree-style storage:

- PostgreSQL
- MySQL/InnoDB
- SQLite

Examples of systems using LSM-style storage:

- Cassandra
- RocksDB
- LevelDB
- HBase

---

# 2. B-Tree Architecture

A simplified B+Tree looks like:

```text
                 Root
                  │
          ┌───────┼───────┐
          ↓       ↓       ↓
       Internal Internal Internal
          │       │       │
          ↓       ↓       ↓
        Leaves → Leaves → Leaves
```

Data is kept in sorted order.

When you modify a record, the database finds the appropriate page and modifies it.

```text
Client
  ↓
B-Tree
  ↓
Find page
  ↓
Modify page
  ↓
Write page
```

The tree is continuously maintained.

---

# 3. LSM-Tree Architecture

LSM stands for:

> **Log-Structured Merge-Tree**

The basic architecture is:

```text
                 Client
                   │
                   ↓
                  WAL
                   │
                   ↓
               MemTable
                   │
            MemTable becomes full
                   │
                   ↓
                SSTable
                   │
             More SSTables
                   │
                   ↓
               Compaction
                   │
                   ↓
          Larger SSTables
```

The important idea:

> **Writes are accumulated and written sequentially instead of constantly modifying existing disk pages.**

---

# 4. The Biggest Difference: Writes

This is probably the most important difference.

## B-Tree

Suppose you want to update:

```text
user_id = 500
```

The database:

```text
Find the correct B-Tree page
        ↓
Modify it
        ↓
Write it back
```

There can be random writes.

---

## LSM-Tree

The same update:

```text
user_id = 500
```

goes into:

```text
MemTable
```

Then eventually:

```text
MemTable
   ↓
Sequentially written
   ↓
SSTable
```

So LSM-Trees are designed to turn many small/random writes into larger sequential writes.

---

# 5. Why Are Sequential Writes Important?

Imagine you need to write:

```text
A
B
C
D
E
```

A sequential write is:

```text
A → B → C → D → E
```

A random workload might be:

```text
D → A → E → B → C
```

Historically, sequential writes were dramatically faster than random disk writes.

Modern SSDs have reduced this difference, but write amplification and storage behavior still make the distinction important.

---

# 6. Write Performance

Generally:

```text
LSM → Better write throughput
B-Tree → More expensive writes
```

Why?

Because LSM-Trees can batch writes.

Example:

```text
Write 1
Write 2
Write 3
Write 4
Write 5
```

Instead of individually modifying different pages:

```text
Random page
Random page
Random page
Random page
Random page
```

they can accumulate them:

```text
MemTable

1
2
3
4
5

↓

One larger sequential write
```

This is particularly attractive for **write-heavy workloads**.

---

# 7. But LSM Has a Hidden Cost: Compaction

This is extremely important.

Suppose you have:

```text
SSTable 1

SSTable 2

SSTable 3

SSTable 4
```

The database periodically merges them:

```text
SSTable 1
      +
SSTable 2
      +
SSTable 3
      +
SSTable 4

       ↓

Compaction

       ↓

SSTable 5
```

This means the database is writing data multiple times.

So LSM-Trees have a phenomenon called:

> **Write amplification**

---

# 8. Write Amplification

Suppose you write:

```text
100 GB
```

to the database.

The database might eventually write:

```text
100 GB → Initial SSTables

+ 200 GB → Compaction

+ 300 GB → More compaction
```

The exact amount depends heavily on the implementation and workload.

The important concept is:

> **The database may write the same logical data to storage multiple times.**

B-Trees can also have write amplification, especially due to page writes and maintenance, but LSM compaction can make it particularly significant.

---

# 9. Read Performance

Now we get the opposite trade-off.

### B-Tree

Usually:

```text
Root
 ↓
Internal node
 ↓
Leaf
 ↓
Data
```

A lookup follows a relatively predictable path.

```text
O(log N)
```

---

### LSM-Tree

A key might exist in:

```text
MemTable

SSTable 1

SSTable 2

SSTable 3

SSTable 4
```

The system may need to check multiple structures.

So LSM-Trees need additional mechanisms to make this efficient.

---

# 10. Bloom Filters

One important optimization is the **Bloom filter**.

Suppose we're looking for:

```text
user_id = 500
```

Before reading an SSTable, the database can ask:

> "Could this SSTable contain key 500?"

Bloom filter:

```text
SSTable 1 → Definitely NOT

SSTable 2 → Definitely NOT

SSTable 3 → Maybe

SSTable 4 → Definitely NOT
```

So the database only reads SSTable 3.

Important:

> A Bloom filter can say **"definitely not"** or **"maybe"**, but never "definitely yes."

---

# 11. Indexes Also Help

SSTables are sorted.

For example:

```text
apple
banana
car
dog
elephant
...
```

The database can maintain an index such as:

```text
apple   → block 1
car     → block 2
elephant → block 3
```

Then it can quickly locate the relevant block.

So LSM-based engines use things like:

- Bloom filters
- Sparse indexes
- Block indexes
- Caches

to make reads efficient.

---

# 12. Range Queries

This is where both approaches can perform well, but the details differ.

Suppose:

```sql
WHERE age >= 20
AND age <= 30
```

B-Tree:

```text
Find 20

↓

Walk through adjacent leaf pages

↓

20 → 21 → 22 → ... → 30
```

This is one of the things B+Trees are particularly good at.

---

LSM:

Each SSTable is also sorted:

```text
SSTable 1:
10 → 30

SSTable 2:
15 → 25

SSTable 3:
20 → 40
```

The engine needs to read/merge ranges across multiple SSTables.

So range queries can become more complicated when there are many overlapping SSTables.

Compaction helps reduce this problem.

---

# 13. Updating Data

Consider:

```text
user 500 → Alice
```

Now:

```text
user 500 → Bob
```

## B-Tree

The existing value can be updated in its page.

Conceptually:

```text
Alice

↓

Bob
```

---

## LSM

The old value usually remains in an older SSTable.

A newer value is written:

```text
Old SSTable:

500 → Alice


New SSTable:

500 → Bob
```

During reads:

```text
Bob wins
```

Later, compaction removes the obsolete value.

---

# 14. Deletes

Same concept.

## B-Tree

The database can remove the record from the tree.

---

## LSM

It usually writes a:

```text
Tombstone
```

Example:

```text
500 → TOMBSTONE
```

The old value may still exist in an older SSTable.

Later:

```text
Compaction

Old value + Tombstone

↓

Removed
```

---

# 15. Space Amplification

LSM-Trees can temporarily contain:

```text
Old value

New value

Tombstone
```

at the same time.

For example:

```text
SSTable 1
500 → Alice

SSTable 2
500 → Bob

SSTable 3
500 → TOMBSTONE
```

Only one logical record exists, but storage temporarily contains multiple representations.

Compaction cleans this up.

Therefore:

> **LSM-Trees can have significant space amplification before compaction catches up.**

B-Trees generally maintain a more direct representation of the current data, although they also have storage overhead and fragmentation.

---

# 16. Read Amplification

Another important concept is:

> **Read amplification**

This means a single logical read may require multiple physical reads.

For LSM:

```text
Read key 500

↓

MemTable

↓

SSTable 1

↓

SSTable 2

↓

SSTable 3

↓

Result
```

Bloom filters and indexes reduce this.

Compaction also reduces it.

---

# 17. Three Important Amplifications

When studying LSM-Trees, remember these three:

### Write Amplification

Data gets written multiple times.

```text
Write

↓

Compaction

↓

Rewrite

↓

Compaction

↓

Rewrite
```

---

### Read Amplification

One logical read may touch multiple structures.

```text
Read

↓

MemTable
+
SSTable 1
+
SSTable 2
+
SSTable 3
```

---

### Space Amplification

Multiple versions temporarily occupy storage.

```text
Old value
+
New value
+
Tombstone
```

These are some of the main costs of LSM-based storage engines.

---

# 18. B-Tree Amplification

B-Trees aren't free either.

For example, updating a small value may require writing an entire database page.

Imagine:

```text
Page = 16 KB

Record = 100 bytes
```

You change the 100-byte record.

The storage engine may need to write a much larger page.

This is another form of write amplification.

So the comparison isn't:

```text
B-Tree = no write amplification
LSM = write amplification
```

It's more accurate to say:

> **Both can have write amplification, but the mechanisms are different.**

---

# 19. Crash Recovery

Both approaches use mechanisms such as a **Write-Ahead Log (WAL)**.

### B-Tree

```text
Write

↓

WAL

↓

Modify B-Tree page
```

If the system crashes, WAL helps recover the changes.

---

### LSM

```text
Write

↓

WAL

↓

MemTable

↓

SSTable
```

If the system crashes before the MemTable is flushed:

```text
WAL

↓

Rebuild MemTable
```

So both can provide durability.

---

# 20. Storage Layout

## B-Tree

The data structure itself is maintained on disk.

```text
Disk

┌──────────────┐
│ Root         │
├──────────────┤
│ Internal     │
├──────────────┤
│ Internal     │
├──────────────┤
│ Leaf         │
├──────────────┤
│ Leaf         │
└──────────────┘
```

Pages can be modified in place or through mechanisms such as copy-on-write, depending on the implementation.

---

## LSM

The disk contains immutable files:

```text
Disk

SSTable 1
SSTable 2
SSTable 3
SSTable 4
```

Compaction periodically reorganizes them.

---

# 21. Concurrency

B-Trees require careful coordination when multiple operations modify the same tree.

For example:

```text
Transaction A
       ↓
Modify page

Transaction B
       ↓
Modify same page
```

The database needs locking/latching and transaction mechanisms to keep the structure consistent.

LSM-Trees benefit from immutable SSTables.

Once an SSTable is created:

```text
SSTable

      ↓

Immutable
```

Multiple readers can safely read it without worrying about someone modifying the same file.

However, LSM systems still have substantial concurrency complexity around MemTables, compaction, transactions, and metadata.

So:

> **Immutable SSTables simplify some concurrency problems, but LSM-Trees are not automatically "concurrency-free."**

---

# 22. SSDs Changed the Situation

Historically, B-Tree vs LSM was heavily influenced by:

```text
HDD

Random I/O = VERY expensive

Sequential I/O = much faster
```

Therefore LSM-Trees had a huge advantage for write-heavy workloads.

With SSDs:

```text
Random I/O
       ↓
Much faster
```

But random vs sequential behavior, write endurance, write amplification, caching, and I/O parallelism still matter.

So LSM-Trees remain very useful on SSDs.

---

# 23. Workload Matters

There isn't a universal winner.

## Write-Heavy Workload

Example:

```text
90% writes
10% reads
```

LSM-Trees are often attractive.

```text
LSM
 ↓
Fast writes
 ↓
Batching
 ↓
Sequential I/O
```

---

## Read-Heavy Workload

Example:

```text
10% writes
90% reads
```

B-Trees can be very attractive.

```text
B-Tree
 ↓
Predictable lookup
 ↓
Few page accesses
```

But modern LSM engines can also perform extremely well for reads with sufficient memory, caching, indexes, and appropriate compaction.

---

# 24. Workload With Lots of Updates

Suppose:

```text
user 1 → value A
user 1 → value B
user 1 → value C
user 1 → value D
```

LSM temporarily stores multiple versions:

```text
A
B
C
D
```

until compaction.

B-Tree can update the existing record/page more directly.

So workloads with frequent updates can have different trade-offs depending on the implementation.

---

# 25. Range Queries

### B-Tree

Excellent for ordered access:

```text
10
11
12
13
14
15
```

You can find the beginning and walk through neighboring leaf pages.

### LSM

Each SSTable is sorted, but the range may exist across multiple SSTables:

```text
SSTable 1 → 10–20
SSTable 2 → 15–30
SSTable 3 → 25–40
```

The engine has to merge the relevant ranges.

Compaction reduces the number of overlapping files.

---

# 26. Predictability

B-Trees often provide more predictable read behavior:

```text
Root
 ↓
Internal
 ↓
Leaf
```

LSM read behavior can depend on:

```text
Number of SSTables
+
Compaction state
+
Bloom filters
+
Cache
+
MemTable
```

So LSM performance can be more sensitive to compaction and configuration.

---

# 27. Compaction Is Both a Feature and a Cost

This is one of the most important things to understand about LSM.

Compaction:

### Helps

```text
Fewer SSTables
 ↓
Less read amplification
 ↓
Less space amplification
```

But:

### Costs

```text
CPU
+
Disk I/O
+
Write amplification
```

So the database is constantly balancing:

```text
Fast writes

       VS

Efficient reads
```

---

# 28. Simple Analogy

Imagine you own a library.

## B-Tree

You maintain one organized catalog.

When someone changes a book's information:

```text
Find the book

↓

Open its catalog page

↓

Modify it
```

The catalog is continuously maintained.

---

## LSM

You don't modify the main catalog every time.

Instead:

```text
New changes
     ↓
Daily notes
     ↓
New sorted catalog
```

Eventually you merge all the catalogs:

```text
Catalog 1
+
Catalog 2
+
Catalog 3

↓

New Catalog
```

That's compaction.

---

# 29. Side-by-Side Comparison

| Feature | B-Tree | LSM-Tree |
|---|---|---|
| Basic structure | Mutable tree | MemTable + SSTables |
| Writes | Random/page-oriented | Append/batch-oriented |
| Write throughput | Usually lower | Usually higher |
| Read latency | Usually predictable | Can vary with SSTable count/compaction |
| Point reads | Excellent | Good with indexes/Bloom filters |
| Range queries | Excellent | Good, but may require merging |
| Updates | Modify existing pages | Write newer versions |
| Deletes | Remove/update tree entry | Tombstones |
| Compaction | No traditional SSTable compaction | Essential |
| Write amplification | Exists | Can be significant |
| Read amplification | Usually lower | Can be higher |
| Space amplification | Usually lower | Can be higher before compaction |
| Concurrency | Mutable structure requires coordination | Immutable SSTables simplify some reads |
| Best suited for | Balanced read/write workloads | Write-heavy workloads |

---

# 30. The Core Trade-Off

You can summarize the entire comparison like this:

```text
                 B-Tree
                   │
        Maintain data in place
                   │
          ┌────────┴────────┐
          ↓                 ↓
     Better reads       More write work


                 LSM
                   │
      Accumulate + merge later
                   │
          ┌────────┴────────┐
          ↓                 ↓
     Better writes      More read/merge
                         + compaction work
```

This isn't an absolute rule, but it's a useful mental model.

---

# 31. When Would You Choose Each?

### B-Tree is attractive when:

- You need predictable read latency.
- You perform lots of point lookups.
- You perform lots of range queries.
- Your workload is balanced between reads and writes.
- You want to avoid a separate compaction process.
- You need mature transactional behavior.

---

### LSM-Tree is attractive when:

- You have very high write throughput.
- Your workload is write-heavy.
- You can tolerate background compaction.
- Sequential/batched writes are beneficial.
- You need to ingest large amounts of data.
- You're building a distributed/write-intensive system.

Again, real database selection depends on much more than just B-Tree vs LSM.

---

# 32. The Most Important Mental Model

Remember these two pictures.

### B-Tree

```text
             Tree
              │
       ┌──────┼──────┐
       ↓      ↓      ↓
     Pages  Pages  Pages
       ↓      ↓      ↓
     Data   Data   Data

Modify existing pages
```

### LSM

```text
              Memory
                │
             MemTable
                │
                ↓
             SSTable
                │
        ┌───────┼───────┐
        ↓       ↓       ↓
      SSTable SSTable SSTable
        │       │       │
        └───────┼───────┘
                ↓
            Compaction
                ↓
          Larger SSTable
```

---

# Final Takeaway

The fundamental difference is:

> **B-Trees keep a sorted data structure continuously updated, while LSM-Trees turn writes into immutable sorted files and merge those files later.**

From that one difference, most of the other characteristics follow:

```text
B-Tree
  ↓
Modify pages
  ↓
Better predictable reads
  ↓
More random write work


LSM
  ↓
Append/batch writes
  ↓
Fast writes
  ↓
Multiple SSTables
  ↓
Compaction
  ↓
Write/read/space amplification
```
