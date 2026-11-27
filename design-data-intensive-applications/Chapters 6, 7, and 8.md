Chapters 6, 7, and 8 of *Designing Data-Intensive Applications (2nd edition)* fit together as three layers of building a reliable, scalable database:

- **Chapter 6 — Replication:** How do we keep copies of data on multiple nodes?
- **Chapter 7 — Sharding:** How do we split a large dataset across nodes?
- **Chapter 8 — Transactions:** How do we keep operations correct when failures and concurrent requests happen?

The key idea is that **replication improves availability and read capacity, sharding distributes data and workload, and transactions protect correctness**. They solve different problems, but a real database often needs all three.

## **1. One diagram connecting the chapters**

## **Your application**

Reads and writes data

### **Chapter 7 — Sharding**

Split the dataset into partitions so different nodes handle different data.

**Shard A**

Users 1–100

**Shard B**

Users 101–200

**Shard C**

Users 201–300

Each shard may have its own replicas

### **Chapter 6 — Replication**

**Leader**

Accepts writes in a leader-based setup

**Followers**

Replicate changes; may serve reads

Operations may involve one or multiple records, shards, or nodes

### **Chapter 8 — Transactions**

Protect correctness using atomicity, isolation, concurrency control, and—when needed—distributed commit protocols.

*Important:* This is a conceptual diagram, not a requirement that every database uses this exact architecture. Replication and sharding can be combined in different ways, and transactions can operate at different scopes.

## **2. Summary table: how the chapters differ**

| Dimension          | Chapter 6: Replication                                | Chapter 7: Sharding                                           | Chapter 8: Transactions                                       |
| ------------------ | ----------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| Main question      | How do we keep multiple copies?                       | How do we divide the data?                                    | How do we keep operations correct?                            |
| Basic technique    | Copy changes to replicas                              | Assign data partitions to nodes                               | Group operations into transactions                            |
| Main benefit       | Availability, fault tolerance, read scaling           | Storage and workload scaling                                  | Correctness despite failures and concurrency                  |
| Key challenge      | Replication lag and conflicting writes                | Uneven distribution and hot spots                             | Race conditions, partial failures, isolation                  |
| Important concepts | Leaders, followers, replication lag, failover         | Partition keys, hash/range sharding, rebalancing              | ACID, MVCC, isolation levels, serializability, 2PC            |
| Typical failure    | A follower has stale data                             | One shard becomes overloaded                                  | Two requests produce an incorrect result                      |
| Key trade-off      | Stronger consistency may cost latency or availability | Distributed queries and cross-shard operations add complexity | Stronger guarantees may reduce throughput or increase latency |

## **3. One practical example: a social media application**

Imagine you're building a service like Eitaa with millions of users, messages, and channels.

**Chapter 6 — Replication**

A shard stores channel messages on a leader and copies changes to follower replicas. If a follower is behind, a user reading from it might not see a newly published message yet.

Question: Is this copy up to date, and what happens if a node fails?

**Chapter 7 — Sharding**

Store different channels or groups of channel IDs on different shards. Requests can be routed to the shard responsible for the relevant channel.

Question: Which node owns this data, and is the workload balanced?

**Chapter 8 — Transactions**

Suppose processing a payment must both deduct money from one account and credit another. The two changes must not leave the database in a half-completed state. If the accounts are on different shards, the database may need a distributed transaction.

Question: Do all required changes happen correctly, even with concurrent requests or failures?

## **4. How the concepts interact**

These are the connections worth remembering for system design and interviews:

1\. **Sharding + replication:** Each shard can have replicas. Sharding spreads the dataset across groups of nodes; replication maintains copies within each group. In a common leader-based setup, each shard has its own leader.

2\. **Sharding + transactions:** A transaction confined to one shard is generally simpler. A transaction touching multiple shards needs coordination to preserve atomicity across them, potentially using a distributed commit protocol such as two-phase commit (2PC).

3\. **Replication + transactions:** Replication determines how updates propagate across copies. Transactions determine which operations are treated as a logical unit and what isolation guarantees apply. Replication alone does not guarantee that concurrent application operations preserve business rules.

4\. **All three together:** A scalable transactional database can shard data, replicate each shard, and coordinate transactions across shards. This is possible, but the guarantees and costs depend on the database's implementation.

## **5. A quick mental model**

**Chapter 6**

Copies of the data

“What if a node fails or a copy is stale?”

**Chapter 7**

Distribution of the data

“How can many nodes share the workload?”

**Chapter 8**

Correctness of operations

“How can operations remain correct under concurrency and failure?”

**The big takeaway:** Chapters 6 and 7 explain how data is stored across machines; Chapter 8 explains the safety guarantees operations need when accessing and modifying that data. Neither replication nor sharding automatically gives you correct transactions—the database must explicitly implement the required guarantees.
