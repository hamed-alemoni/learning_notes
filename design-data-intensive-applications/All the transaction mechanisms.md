# **DDIA Chapter 8 — All the transaction mechanisms, explained**

Chapter 8 of *Designing Data-Intensive Applications* is about **Transactions**. Its central question is:

**How can a database preserve correct results when transactions overlap, errors happen, or data is spread across multiple machines?**

I’ll follow the chapter’s main concepts and mechanisms, from basic transaction guarantees through concurrency control and distributed transactions. The explanations below are grounded in the Chapter 8 text you shared.

## **1. The big picture**

**Transaction guarantees — ACID**

What properties should a transaction provide?

**Isolation and concurrency control**

What happens when transactions overlap?

**Serializable execution mechanisms**

Serial execution, 2PL, and SSI

**Distributed transactions**

How multiple machines coordinate commit and failure recovery

A key distinction: **ACID describes guarantees; mechanisms are the techniques databases use to provide those guarantees.** Different databases can implement the same guarantee differently.&#x20;

Pasted text(7).txt



## **2. ACID: the guarantees**

| Property        | Simple meaning                                                                                                     | Example                                                    |
| --------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| **Atomicity**   | All operations in the transaction happen, or none do.                                                              | A bank transfer cannot permanently debit only one account. |
| **Consistency** | The transaction preserves defined database invariants.                                                             | An account balance must obey the application's rules.      |
| **Isolation**   | Concurrent transactions must not interfere in ways prohibited by the isolation level.                              | Two purchases must not both claim the last available item. |
| **Durability**  | Once a transaction is committed, its result survives the failures covered by the database's durability guarantees. | A confirmed payment should not disappear after a crash.    |

Remember that consistency does not automatically mean every business rule is known to the database. The application and schema must define the relevant constraints.

## **3. Transaction errors and retries**

A transaction can fail because of a constraint violation, a concurrency conflict, a deadlock, a network interruption, or a machine failure.

The database may **abort** the transaction rather than leave it partially applied. The application can sometimes retry an aborted transaction.

But retries have traps:

- A transaction may have committed even though the client never received the confirmation. Retrying it blindly can duplicate the operation.
- Retrying during overload can increase the overload.
- Permanent errors, such as invalid input, generally will not be fixed by retrying.
- External side effects, such as sending an email, may occur even if a database transaction aborts.

The book therefore emphasizes careful retry logic, bounded retries, backoff, and idempotency where appropriate.&#x20;

Pasted text(7).txt



## **4. Isolation levels and the anomalies they prevent**

Isolation levels define which effects of concurrent transactions a database allows. The chapter starts with weaker levels before explaining stronger ones.

### **Read uncommitted**

A transaction may read data written by another transaction before that write has committed. This permits **dirty reads**.

Example: Transaction A changes a balance from €100 to €20 but later aborts. Transaction B may have read €20 even though that value was never committed.

The book notes that implementations of read uncommitted still commonly prevent dirty writes.

### **Read committed**

A transaction reads only committed data and prevents dirty writes.

However, a row can change between two reads in the same transaction, and a query can observe different committed states at different times.

The chapter discusses these anomalies:

- **Dirty read:** reading another transaction's uncommitted data.
- **Dirty write:** overwriting data written by another transaction that has not committed or aborted.
- **Nonrepeatable read:** reading the same row twice and getting different values.
- **Read skew:** reading related data from inconsistent points in time.

For example, during a transfer between two of Aaliyah's accounts, one query could see the old balance in one account and the new balance in the other, making the total appear temporarily wrong.&#x20;

Pasted text(7).txt



### **Snapshot isolation and MVCC**

**Snapshot isolation** gives a transaction a consistent view of committed data from a particular point in time. Later changes made by other transactions do not suddenly appear in that transaction's snapshot.

A common implementation technique is **Multiversion Concurrency Control (MVCC)**:

- Keep multiple versions of records.
- Use transaction metadata to determine which versions are visible.
- Let readers use an appropriate committed version while other transactions write new versions.

This is useful for consistent reads, backups, and long-running analytical queries. Readers generally do not need to block writers, and writers generally do not need to block readers under snapshot isolation. Competing writes to the same record may still conflict.&#x20;

Pasted text(7).txt



But snapshot isolation is not the same as serializable isolation. It can still permit anomalies such as write skew.

### **Write skew and phantoms**

Consider a rule that at least one doctor must remain on call. Two transactions each see that two doctors are on call, then independently mark a different doctor as off call. Each transaction changes a different row, so a simple check for conflicting writes may not catch the problem. Both can commit, leaving nobody on call.

This is **write skew**: transactions make decisions based on a shared condition, then modify different records in ways that jointly violate the condition.

A **phantom** is a problem involving a query's result set changing—for example, a new row appearing that matches a condition a transaction previously checked.

These examples explain why snapshot isolation alone cannot prevent every race condition.

## **5. Preventing lost updates**

A **lost update** happens when two transactions read the same old value, independently calculate new values, and one overwrites the other's result.

Suppose a counter starts at 10:

1. Transaction A reads 10 and plans to add 1.
2. Transaction B reads 10 and plans to add 1.
3. A writes 11.
4. B writes 11.

The final result is 11, even though two increments should have produced 12.

Chapter 8 discusses several ways to prevent this problem.

### **Mechanism 1: Atomic update operations**

Let the database perform the increment as one atomic operation instead of having the application read, calculate, and write a value.

```
UPDATE counters
SET value = value + 1
WHERE id = 1;
```

The database coordinates the concurrent updates so that both increments can be applied.

### **Mechanism 2: Explicit locking**

Lock the relevant record before reading and changing it. Another transaction that needs the conflicting lock must wait.

```
BEGIN;

SELECT balance
FROM accounts
WHERE id = 1
FOR UPDATE;

-- Calculate and apply the update.

COMMIT;
```

The example uses a common SQL locking feature; exact behavior depends on the database.

### **Mechanism 3: Compare-and-set**

Update a value only if it still matches the version or value you previously read. If another transaction changed it, the update fails and the application can retry.

### **Mechanism 4: Automatic conflict detection**

Some databases detect concurrent updates that would cause a lost update and abort one transaction rather than silently overwriting the other.

The chapter also discusses the difference between a database automatically detecting lost updates and an application explicitly acquiring locks. The right mechanism depends on the database and the operation.&#x20;

Pasted text(7).txt



## **6. Serializability: three main implementation mechanisms**

The chapter identifies three main ways to achieve **serializable isolation**: actual serial execution, two-phase locking, and serializable snapshot isolation.&#x20;

Pasted text(7).txt



### **Mechanism A: Actual serial execution**

The database executes one transaction at a time on a single thread.

Transaction A

Transaction B

Transaction C

No transaction executes concurrently with another in this serial execution loop.

**Why it works:** if transactions cannot overlap, their operations cannot create concurrency race conditions within that execution loop.

**Advantages**

- Simple concurrency model.
- No need to detect conflicts between simultaneously executing transactions.
- Avoids locking overhead associated with concurrent transaction execution.

**Disadvantages**

- Throughput is limited by the capacity of the execution thread or CPU core.
- Long-running transactions can delay every transaction behind them.
- Transactions need to be short and fast.

The book describes how sharding can let multiple independent serial execution loops process transactions in parallel. However, transactions crossing shard boundaries still need coordination.&#x20;

Pasted text(7).txt



### **Mechanism B: Two-phase locking (2PL)**

Unlike serial execution, 2PL permits concurrent execution but uses locks to prevent unsafe interactions.

The core rules are:

- Multiple transactions may hold shared locks to read the same object.
- A transaction that writes needs exclusive access.
- Locks are held until the transaction commits or aborts.
- Conflicting readers and writers must wait for one another.

For example, if Transaction A is reading a row under 2PL, Transaction B cannot modify that row until A finishes. This prevents B from changing data that A is relying on during its transaction.&#x20;

Pasted text(7).txt



**Deadlock handling:** two transactions may each wait for a lock held by the other. The database can detect this deadlock, abort one transaction, and allow the other to proceed. The aborted transaction may then be retried.&#x20;

Pasted text(7).txt



#### **Predicate locks**

A row lock protects a particular existing row. But what if a transaction queries a set of rows defined by a condition?

For example:

```
SELECT *
FROM bookings
WHERE room_id = 123
  AND start_time < '2026-10-20 13:00'
  AND end_time > '2026-10-20 12:00';
```

A concurrent transaction could insert a new booking that matches this condition. The new row did not exist when the first transaction ran its query.

A **predicate lock** protects the set of records matching a query condition, including records that might be inserted later. This prevents phantom-related anomalies.

#### **Index-range locks**

Predicate locks can be expensive to implement. The book describes **index-range locks**, also called next-key locks, as a practical approximation. They protect an index entry or range rather than precisely tracking every predicate.

They may block some operations that would not actually conflict, but they reduce the overhead of protecting query ranges.&#x20;

Pasted text(7).txt



**Main trade-off of 2PL:** strong isolation, but waiting, lock contention, deadlocks, and unpredictable latency can become significant under heavy workloads.

### **Mechanism C: Serializable snapshot isolation (SSI)**

SSI combines two ideas:

1. Transactions read from consistent snapshots using snapshot isolation and MVCC.
2. The database detects conflicts that could make the overall execution nonserializable.

Instead of immediately blocking every potentially conflicting transaction, SSI lets transactions proceed optimistically. Before allowing a transaction to commit, it checks whether the transaction's reads and writes have created a dangerous dependency. If so, the database aborts a transaction to prevent a nonserializable result.&#x20;

Pasted text(7).txt



The book describes two important kinds of detection:

- **Stale snapshot reads:** a transaction ignored another transaction's uncommitted change when taking its snapshot, but that change later committed. The database checks whether this invalidates the transaction's assumptions.
- **Writes affecting prior reads:** one transaction changes data or a query result on which another transaction relied. The database tracks these dependencies and may abort a transaction.

SSI uses tracking mechanisms similar in concept to locks, but the tracking acts as a warning or tripwire rather than necessarily blocking the other transaction.&#x20;

Pasted text(7).txt



**Advantages**

- Readers do not generally block writers, and writers do not generally block readers.
- It supports consistent snapshots and can scale beyond a single execution thread.
- It provides serializable isolation when implemented correctly.

**Disadvantages**

- Tracking dependencies has overhead.
- Some transactions must be aborted and retried.
- High contention can lead to many aborts.

### **Comparing the three mechanisms**

| Mechanism        | How it prevents anomalies                                    | Main trade-off                         |
| ---------------- | ------------------------------------------------------------ | -------------------------------------- |
| Serial execution | Prevents transactions from overlapping in the execution loop | Limited by the capacity of that loop   |
| 2PL              | Blocks conflicting operations with locks                     | Waiting, deadlocks, and contention     |
| SSI              | Detects dangerous dependencies and aborts transactions       | Conflict-tracking overhead and retries |

These are alternative approaches to achieving serializability, not three mandatory steps that every database runs in sequence.

## **7. Materializing conflicts**

The book describes another technique for handling phantom-related problems: **materializing conflicts**.

Suppose a booking system must prevent two customers from booking the same room for overlapping times. It can create additional rows representing the time slots or resources being reserved. Transactions then contend over concrete records rather than relying only on a query condition.

This converts an abstract conflict—two queries whose conditions overlap—into a conflict over existing rows that can be locked.

The drawback is that designing these records can be difficult, and concurrency-control details leak into the application's data model. The book therefore treats this as a last resort when better alternatives are unavailable.&#x20;

Pasted text(7).txt



## **8. Distributed transactions: coordinating commit across machines**

So far, we've discussed how transactions interact with one another. A different problem arises when a single transaction writes to multiple machines.

For example, a transfer modifies Alice's account on Shard A and Bob's account on Shard B. Sending independent commit requests to both shards is insufficient: one could commit while the other aborts.

The book calls this the **atomic commitment problem**.&#x20;

Pasted text(7).txt



### **Two-phase commit (2PC)**

2PC uses a coordinator and participating database nodes.

**Phase 1**

**Prepare**

The coordinator asks all participants whether they can commit. Each participant checks its transaction and, if it votes Yes, promises it can commit later.

**Phase 2**

**Commit or abort**

If all participants vote Yes, the coordinator records the commit decision durably and sends commit requests. If a participant votes No, the coordinator decides to abort.

The durable decision matters because the coordinator may crash after some participants receive the decision but before others do. Participants that have prepared cannot safely decide on their own whether to commit or abort. They may have to wait for the coordinator to recover.

**2PC provides atomic commit, but it can block during failures.** It is not the same as 2PL: 2PC coordinates a distributed commit decision, while 2PL controls concurrent access to data.&#x20;

Pasted text(7).txt



### **XA transactions**

**XA** is a standard for coordinating transactions across heterogeneous technologies, such as a database and a message broker, using a transaction coordinator and 2PC.

The book identifies several drawbacks:

- The coordinator can become a single point of failure.
- Prepared transactions can remain in doubt if the coordinator is unavailable.
- Participants may hold locks while waiting for the outcome.
- Coordinating different technologies makes features such as cross-system deadlock detection difficult.

The book contrasts this with database-internal distributed transactions, where the database can coordinate its own shards more closely.&#x20;

Pasted text(7).txt



### **Exactly-once message processing without distributed transactions**

The chapter revisits message processing and explains that 2PC is not always necessary for exactly-once effects.

One alternative is to store a message's unique ID and the resulting database changes in the **same database transaction**:

1. Check whether the message ID has already been processed.
2. If it has, skip the duplicate work.
3. Otherwise, record the ID and apply the database changes in one transaction.
4. Commit, then acknowledge the message to the broker.

If the consumer crashes after committing but before acknowledging the message, the broker may deliver it again. The recorded ID lets the consumer recognize the duplicate and avoid applying the changes twice.

This makes processing idempotent for the database effects protected by that transaction. It does not automatically make arbitrary external side effects, such as sending an email, exactly once.&#x20;

Pasted text(7).txt



### **Distributed transactions inside a database**

The book also discusses database-internal transactions across shards, including NewSQL systems. These systems can combine distributed transaction coordination with replication and concurrency-control protocols.

It points ahead to Chapter 10, where consensus algorithms explain how distributed systems can replicate coordination state and recover from failures while maintaining strong consistency.&#x20;

Pasted text(7).txt



## **9. Final summary: which mechanism solves which problem?**

| Problem                                                                     | Mechanism from Chapter 8                                            |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| A transaction partially fails                                               | Atomicity and abort/rollback                                        |
| An application retries an operation                                         | Retry logic and idempotency                                         |
| A transaction reads uncommitted data                                        | Read-committed isolation or stronger guarantees                     |
| A long query needs a consistent point-in-time view                          | Snapshot isolation and MVCC                                         |
| Two concurrent updates overwrite each other                                 | Atomic updates, locking, compare-and-set, or conflict detection     |
| Concurrent transactions violate a business invariant                        | Serializable isolation                                              |
| Transactions need to be serialized                                          | Serial execution                                                    |
| Conflicting reads and writes must wait                                      | 2PL                                                                 |
| A query's result could change due to new matching rows                      | Predicate locks or index-range locks                                |
| Transactions should proceed concurrently, with dangerous conflicts detected | SSI                                                                 |
| One transaction writes to several shards                                    | Distributed transaction coordination, such as 2PC                   |
| A transaction spans different technologies                                  | XA or an alternative application-level design                       |
| A message may be redelivered after a crash                                  | Idempotent processing using a message ID and a database transaction |

The most important conceptual distinction is:

- **Isolation mechanisms** determine how concurrent transactions interact.
- **Atomic commit mechanisms** determine whether a transaction involving several participants commits or aborts as a unit.
- **Recovery and retry mechanisms** help the system continue after failures without duplicating effects or leaving partial results.

Chapter 8 explores these mechanisms because no single technique solves every transaction problem. Each provides particular guarantees and introduces its own costs.
