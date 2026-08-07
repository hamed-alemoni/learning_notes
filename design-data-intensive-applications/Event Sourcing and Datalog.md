# Is Event Sourcing a Database? Is Datalog a Database?

## Overview

Both **Event Sourcing** and **Datalog** are often mentioned alongside databases, which can make them seem like database technologies.

However:

- **Event Sourcing is NOT a database.**
- **Datalog is NOT a database.**

They solve completely different problems.

---

# Is Event Sourcing a Database?

## Short Answer

**No.**

Event Sourcing is an **architectural pattern**, not a database.

Think of it like this:

```
Database
    ↓
Where data is stored

Event Sourcing
    ↓
How changes to data are stored
```

A database answers:

> **Where do I store my data?**

Event Sourcing answers:

> **How should I represent changes to my data?**

---

# Traditional Database Approach

Most applications store the **current state**.

Example:

```
Account

Balance = $900
```

Suppose the account originally had:

```
$1000
```

A withdrawal of:

```
-$100
```

updates the balance:

```sql
UPDATE account
SET balance = 900
WHERE id = 1;
```

The previous balance is gone.

The database only knows the latest state.

---

# Event Sourcing Approach

Instead of storing only the current balance, every change is stored as an event.

```
Account Events

+1000   Deposit

-50     Withdrawal

-50     Withdrawal
```

The current balance is calculated by replaying the events.

```
0

+1000

-50

-50

------

900
```

Nothing is ever deleted.

The complete history is preserved.

---

# Where Are Events Stored?

Event Sourcing does **not** require a special database.

Events can be stored in many different systems.

Examples:

- PostgreSQL
- MySQL
- MongoDB
- Apache Kafka
- EventStoreDB

The architectural pattern is independent of the storage technology.

---

# What Is EventStoreDB?

EventStoreDB **is** a database.

It is specifically designed for applications that use Event Sourcing.

Relationship:

```
Event Sourcing
        ▲
        │
Architectural Pattern
        │
        ▼

EventStoreDB

Database
```

Think of it like this:

```
ORM
 ▲
 │
Concept

 │
 ▼

SQLAlchemy

Implementation
```

Event Sourcing is the concept.

EventStoreDB is one implementation that supports it.

---

# Is Datalog a Database?

## Short Answer

**No.**

Datalog is a **declarative query language** (and a logic programming language).

It is used to express relationships and rules.

Think of it as another way to ask questions about data.

---

# SQL

SQL asks questions like:

```sql
SELECT *
FROM employees
WHERE salary > 5000;
```

SQL is designed primarily for relational databases.

---

# Cypher

Cypher is used for graph databases.

Example:

```
(Alice)-[:FRIEND]->(Bob)
```

It naturally expresses graph traversals.

---

# SPARQL

SPARQL is used for RDF triple stores.

It queries data represented as:

```
Subject

Predicate

Object
```

---

# Datalog

Datalog expresses relationships using logical rules.

Example:

```
manager(X, Y)

manager(Y, Z)

↓

manager_of_manager(X, Z)
```

Instead of describing **how** to compute something, you describe the rules that are true.

The Datalog engine derives the results automatically.

---

# Why Is Datalog Useful?

Datalog is particularly good at recursive relationships.

Imagine a company hierarchy.

```
CEO

↓

Manager

↓

Senior Engineer

↓

Junior Engineer
```

Question:

> Find everyone below the CEO.

The number of levels is unknown.

Datalog handles recursive relationships naturally through rules.

Modern SQL databases can also perform recursive queries (using recursive Common Table Expressions), but Datalog was designed around this style of reasoning.

---

# Which Systems Use Datalog?

Several systems use Datalog internally.

Examples:

- Datomic
- XTDB (formerly Crux)
- LogicBlox
- Soufflé

These are databases or tools that support Datalog as their query language or reasoning engine.

---

# Databases vs Query Languages vs Architectural Patterns

It is important to distinguish these categories.

---

## Databases

A database stores data.

Examples:

- PostgreSQL
- MySQL
- MongoDB
- Neo4j
- EventStoreDB

```
Database

↓

Stores Data
```

---

## Query Languages

A query language asks questions about data.

Examples:

- SQL
- Cypher
- SPARQL
- Datalog

```
Query Language

↓

Queries Data
```

---

## Architectural Patterns

Architectural patterns describe how a system should be designed.

Examples:

- Event Sourcing
- CQRS
- Microservices
- MVC

```
Architectural Pattern

↓

Designs Systems
```

---

# Comparison Table

| Item | Category | Purpose |
|------|----------|---------|
| PostgreSQL | Relational Database | Stores relational data |
| MongoDB | Document Database | Stores JSON-like documents |
| Neo4j | Graph Database | Stores nodes and edges |
| EventStoreDB | Event Database | Stores event streams |
| SQL | Query Language | Queries relational databases |
| Cypher | Query Language | Queries graph databases |
| SPARQL | Query Language | Queries RDF triple stores |
| Datalog | Declarative Query / Logic Language | Expresses recursive rules and queries |
| Event Sourcing | Architectural Pattern | Stores state changes as immutable events |

---

# Mental Model

Imagine you are building a house.

### Database

The warehouse that stores building materials.

```
Database

↓

Stores Data
```

---

### Query Language

The language you use to ask workers for materials.

```
Query Language

↓

Retrieves Data
```

---

### Architectural Pattern

The blueprint that describes how the house should be built.

```
Architectural Pattern

↓

Designs the System
```

---

# Key Takeaways

- **Event Sourcing is an architectural pattern**, not a database.
- Event Sourcing stores every state change as an immutable event instead of storing only the latest state.
- Events can be stored in many databases, including PostgreSQL, MongoDB, Kafka, or EventStoreDB.
- **EventStoreDB is a database** specifically designed for Event Sourcing.
- **Datalog is a declarative query language**, not a database.
- Datalog excels at expressing recursive relationships and logical rules.
- Databases store data, query languages retrieve data, and architectural patterns define how systems are designed.

---

# One-Sentence Summary

> **Event Sourcing defines how data changes are modeled, Datalog defines how data is queried using logical rules, and databases are the systems that actually store the data.**
