## 1. Sharding and Secondary Indexes

This is one of the trickier parts of Chapter 7.

Imagine a `users` table:

| user_id | name | city |
|---|---|---|
| 1 | Ali | Tehran |
| 2 | Sara | Shiraz |
| 3 | Reza | Tehran |
| 4 | Mary | Tabriz |

Suppose we shard by:

```text
user_id
```

So:

```text
Shard 1 → user 1, 2
Shard 2 → user 3, 4
```

Now this query is easy:

```sql
SELECT * FROM users WHERE user_id = 3;
```

Because we know:

```text
user_id = 3
      ↓
Shard 2
      ↓
find user
```

The problem starts when we ask:

```sql
SELECT * FROM users WHERE city = 'Tehran';
```

We **don't know which shard** contains Tehran users.

It could be:

```text
Shard 1 → Ali → Tehran
Shard 2 → Reza → Tehran
```

So we potentially have to query **every shard**.

That's the fundamental problem with secondary indexes in a sharded database. Pasted text(6).txt

---

# 2. Local Secondary Index

One solution is:

> Every shard maintains its own secondary index.

For example:

```text
Shard 1
----------------
Users:
Ali → Tehran
Sara → Shiraz

Index:
Tehran → Ali
Shiraz → Sara


Shard 2
----------------
Users:
Reza → Tehran
Mary → Tabriz

Index:
Tehran → Reza
Tabriz → Mary
```

Now:

```sql
WHERE city = 'Tehran'
```

has to ask:

```text
Shard 1 → Tehran → Ali
Shard 2 → Tehran → Reza
```

Then combine the results.

This is called a **local secondary index** because each shard's index only knows about its own data. Pasted text(6).txt

### Advantage

Writes are relatively simple.

If you change:

```text
Ali: Tehran → Mashhad
```

you only update:

```text
Shard 1
```

### Disadvantage

Queries may need to contact **all shards**.

That's called a **scatter/gather** pattern:

```text
                Query
                  ↓
        ┌─────────┼─────────┐
        ↓         ↓         ↓
     Shard 1   Shard 2   Shard 3
        ↓         ↓         ↓
      result    result    result
        └─────────┼─────────┘
                  ↓
               combine
```

---

# 3. Global Secondary Index

The other approach is:

> Create a secondary index that is itself sharded.

For example:

```text
Users are sharded by:
user_id

Secondary index is sharded by:
city
```

So:

```text
User data:

Shard A → users 1,2,3
Shard B → users 4,5,6


Global city index:

Tehran → Shard X
Shiraz → Shard Y
Tabriz → Shard Z
```

Now:

```sql
WHERE city = 'Tehran'
```

can directly go to the shard responsible for:

```text
Tehran
```

This makes reads more efficient.

But there's a new problem.

Suppose:

```text
user 123
city = Tehran
```

and then:

```text
city = Shiraz
```

You need to update:

```text
User-data shard
        +
Global secondary index
```

Those may be **different machines**.

So writes become much more complicated.

---

# 4. The fundamental trade-off

This is worth remembering:

| | Local index | Global index |
|---|---|---|
| Index belongs to | Each shard | Separate distributed index |
| Read query | May contact many shards | Can target relevant index shard |
| Writes | Simpler | More complicated |
| Consistency | Easier | Harder |
| Typical problem | Scatter/gather | Distributed index updates |

So:

> **Local index → easier writes, potentially expensive reads.**  
> **Global index → better reads, more complicated writes.**

This is one of the recurring themes in distributed systems:

> **Making reads easier often makes writes harder, and vice versa.**

---

# 5. Why this matters for Elasticsearch

This should look familiar given your Elasticsearch work.

Suppose you have:

```text
instagram_posts_all
```

and Elasticsearch distributes documents across shards.

You might query:

```text
author_id = 123
```

or:

```text
hashtags contains "AI"
```

or:

```text
text contains "machine learning"
```

The database/search engine has to determine which shards might contain matching documents.

That's one reason distributed search systems have their own mechanisms for routing and distributed query execution.

So Chapter 7's discussion isn't just theoretical—it explains **why distributed databases/search engines become complicated once queries aren't based on the partition key**.

---

# 6. Now Chapter 8: Transactions

Chapter 8 changes the question.

Chapter 7 asked:

> **How do we distribute data across machines?**

Chapter 8 asks:

> **How do we make multiple operations behave correctly when things happen concurrently or fail?**

Imagine a bank transfer:

```text
Ali: 100$
Sara: 50$
```

Transfer $20:

```text
Ali   → 80
Sara  → 70
```

We don't want:

```text
Ali   → 80
Sara  → 50
```

because the money disappeared.

We also don't want:

```text
Ali   → 100
Sara  → 70
```

because money appeared from nowhere.

The two changes need to be treated as **one logical operation**.

That's where transactions come in.

---

# 7. What is a transaction?

A transaction is basically:

> **A group of database operations that the database tries to execute as one logical unit.**

For example:

```text
BEGIN

UPDATE accounts
SET balance = balance - 20
WHERE id = 'Ali';

UPDATE accounts
SET balance = balance + 20
WHERE id = 'Sara';

COMMIT
```

Either:

```text
Both happen
```

or:

```text
Neither happens
```

Ideally, we don't want:

```text
Ali updated ✓
Sara update ✗
```

---

# 8. Why do we need transactions?

There are several reasons.

### Example 1 — Related records

Suppose:

```text
orders
order_items
```

You create an order:

```text
Order #100
```

and its items:

```text
Laptop
Mouse
Keyboard
```

If the database creates the order but crashes before creating the items, you have inconsistent data.

Transactions help prevent that.

The book points out that relational data commonly contains references between records, so several writes may need to be coordinated. 

---

# 9. Denormalized data

Suppose you intentionally store the same information twice.

```text
Customer:
name = Ali
```

and:

```text
Order:
customer_name = Ali
```

Now Ali changes his name:

```text
Ali → Ahmad
```

You need to update both places.

Without proper coordination:

```text
Customer → Ahmad
Order → Ali
```

Now your data disagrees with itself.

The book specifically mentions denormalized data as another reason multi-object transactions are useful. 

---

# 10. Secondary indexes also need transactions

Remember our previous example:

```text
User:
id = 123
city = Tehran
```

Secondary index:

```text
Tehran → 123
```

Now change:

```text
Tehran → Shiraz
```

You need:

```text
User record:
city = Shiraz

AND

Index:
remove 123 from Tehran
add 123 to Shiraz
```

If only one operation succeeds:

```text
User says:
Shiraz

Index says:
Tehran
```

Now the index is incorrect.

That's why the book says secondary indexes also need to be updated together with the underlying data. 

---

# 11. Atomicity

Now we reach **ACID**.

The first important property is:

### Atomicity

Think:

> **All or nothing.**

Suppose:

```text
Transaction:
A = A - 10
B = B + 10
```

Atomicity says:

```text
Both succeed
```

or:

```text
Neither takes effect
```

Not:

```text
A changed
B didn't
```

---

# 12. Isolation

Suppose two users simultaneously modify the same data.

```text
Transaction A
       ↓
      $100

Transaction B
       ↓
      $100
```

Without proper isolation, they can interfere with each other.

Isolation is about controlling:

> **What one transaction is allowed to see while another transaction is running.**

We'll get into the different isolation levels later.

---

# 13. Durability

Once the database says:

```text
COMMIT ✓
```

we expect the data to survive:

```text
process crash
machine restart
power failure
```

That's **durability**.

This connects to something we already studied:

```text
Write
 ↓
WAL / log
 ↓
durable storage
 ↓
COMMIT
```

The database uses mechanisms such as logs to recover after crashes.

---

# 14. Consistency is slightly different

This one causes confusion.

In ACID:

> **Consistency** means the database's defined rules/invariants remain valid before and after the transaction.

For example:

```text
balance >= 0
```

If the database has a constraint:

```text
balance cannot be negative
```

then a transaction shouldn't leave it violated.

So:

```text
Before:
balance = 100

Transaction:
withdraw 50

After:
balance = 50 ✓
```

But:

```text
withdraw 150
```

might violate the constraint:

```text
balance = -50 ✗
```

and the transaction should fail.

---

# 15. ACID in one picture

```text
             TRANSACTION
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
   Atomicity   Isolation   Durability
   all/none    no bad      survives
                interference crash
                  │
                  ↓
             Consistency
          rules stay valid
```

A useful shorthand:

> **A** = All or nothing  
> **C** = Rules remain valid  
> **I** = Concurrent operations don't improperly interfere  
> **D** = Committed data survives crashes

---

# 16. Single-object vs multi-object operations

This is another important distinction in the chapter.

Some databases can guarantee atomicity for **one object**.

For example:

```text
counter = 10
```

You can atomically do:

```text
counter += 1
```

So two users don't accidentally overwrite each other's updates.

But that doesn't necessarily mean the database supports:

```text
Object A
+
Object B
+
Object C
```

as one transaction.

The book specifically distinguishes single-object atomic operations from multi-object transactions. 

---

# 17. Why sharding makes transactions harder

Now connect Chapter 7 and Chapter 8.

Suppose:

```text
Shard 1:
Ali's account

Shard 2:
Sara's account
```

Now we want:

```text
Ali → $20 → Sara
```

The transaction needs:

```text
Shard 1
   +
Shard 2
```

That's a **cross-shard transaction**.

Instead of:

```text
Client
 ↓
one database
 ↓
COMMIT
```

you now have:

```text
             Transaction
                  │
          ┌───────┴───────┐
          ↓               ↓
       Shard 1         Shard 2
       Ali -$20        Sara +$20
          │               │
          └───────┬───────┘
                  ↓
               COMMIT?
```

Now the database needs coordination between machines.

That's much more expensive and complicated.

The book notes that transactions touching multiple shards require coordination across all those shards and are substantially slower than single-shard transactions. 

---

# 18. This gives us a very important architectural principle

When designing a sharded database:

> **Try to keep transactions inside one shard whenever possible.**

For example, suppose:

```text
tenant_id = company_id
```

and most operations are:

```text
one company's data
```

Then you could shard by:

```text
company_id
```

so that:

```text
Company A
   ↓
Shard 1
```

and most transactions involving Company A remain inside Shard 1.

That's one reason **choosing the partition key is such a big architectural decision**.

---

# 19. Serial execution

The next interesting concept in the file is **serial execution**.

Imagine we have:

```text
Transaction A
Transaction B
Transaction C
```

Instead of running them simultaneously:

```text
A ──────────
B ──────────
C ──────────
```

we run:

```text
A
↓
B
↓
C
```

Only one transaction at a time.

This makes concurrency control much easier.

The problem?

A single thread/CPU core becomes the limit.

```text
          Transactions
               ↓
          ┌─────────┐
          │ CPU Core│
          └─────────┘
```

You can't get unlimited write throughput from that.

---

# 20. Sharding can solve that

Suppose:

```text
Shard 1 → CPU 1
Shard 2 → CPU 2
Shard 3 → CPU 3
Shard 4 → CPU 4
```

Now each shard can process transactions independently:

```text
Shard 1 → T1 → T2 → T3

Shard 2 → T4 → T5 → T6

Shard 3 → T7 → T8

Shard 4 → T9 → T10
```

You get parallelism.

But again:

```text
Transaction T
needs Shard 1 + Shard 2
```

Now coordination is necessary.

That's why the book says sharding works particularly well when transactions can be kept within a single shard. Pasted text(7).txt

---

# 21. The big picture so far

You've now encountered a very important chain across DDIA:

```text
                    Huge system
                        │
            ┌───────────┴───────────┐
            ↓                       ↓
       Replication              Sharding
            │                       │
     multiple copies          split the data
            │                       │
            ↓                       ↓
       availability          scale workload
                                    │
                                    ↓
                            partition key
                                    │
                         ┌──────────┴─────────┐
                         ↓                    ↓
                    easy access          bad choice
                         │                    │
                         ↓                    ↓
                  single-shard         cross-shard
                   transaction          transaction
                                              │
                                              ↓
                                        coordination
                                              │
                                              ↓
                                      more complexity
```

And secondary indexes make this even more interesting:

```text
Sharding
   ↓
data distributed
   ↓
secondary index doesn't follow
partition key
   ↓
local/global index
   ↓
distributed queries / coordination
```

---

## The 8 concepts I'd keep in your head

| Concept | Simple meaning |
|---|---|
| **Sharding** | Split data across machines |
| **Partition key** | Determines where a record lives |
| **Local secondary index** | Each shard indexes its own data |
| **Global secondary index** | A distributed index spans the shards |
| **Transaction** | Group of operations treated as one logical unit |
| **Atomicity** | All operations happen or none do |
| **Isolation** | Concurrent transactions don't improperly interfere |
| **Cross-shard transaction** | Transaction involving multiple shards; requires coordination |

The most important connection is:

> **Sharding gives you scalability, but it makes coordination harder. Transactions give you correctness, but cross-shard transactions make that coordination expensive.**

That trade-off is going to show up repeatedly in the next DDIA chapters.
