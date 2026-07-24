# Understanding SQL vs NoSQL Data Modeling

## Overview

The difference between SQL and NoSQL is not simply:

> "SQL is old and NoSQL is new."

The real difference is about **how we model and access data**.

The main question is:

> **How should we store relationships between data?**

Relational databases (SQL) and document databases (NoSQL) make different trade-offs.

---

# Example Domain: Resume System

Imagine we are building a resume application.

We have entities:

- Users
- Organizations
- Schools
- Regions
- Positions

A user can have:

- Multiple jobs
- Multiple schools
- One region

Example:

```
User

 |
 |---- worked at ----> Organization
 |
 |---- studied at ---> School
 |
 |---- lives in -----> Region
```

The challenge is:

> How should we represent these relationships?

---

# SQL Approach (Relational Model)

Relational databases store data in:

- Tables
- Rows
- Columns
- Relationships

Example:

## Users Table

```
users

id | name
---|--------------
1  | Barack Obama
```

---

## Organizations Table

```
organizations

id  | name
----|-------------
513 | White House
514 | US Senate
```

---

## Positions Table

The relationship between users and organizations is stored separately.

```
positions

user_id | org_id | job_title
--------|--------|----------------
1       | 513    | President
1       | 514    | Senator
```

This table is called:

- Join table
- Associative table
- Relationship table

---

# Why Does SQL Store Relationships Separately?

SQL databases usually prefer:

> Store each fact once.

Example:

The fact:

```
White House exists
```

is stored once:

```
organizations table
```

The fact:

```
Barack worked at White House
```

is stored separately:

```
positions table
```

This is called:

> Normalization

---

# NoSQL Approach (Document Model)

Document databases such as MongoDB often store related information together.

Instead of multiple tables:

```
Users

Organizations

Positions
```

You might store one document:

```json
{
  "user_id": 1,
  "name": "Barack Obama",

  "positions": [
    {
      "job_title": "President",
      "org_id": 513
    },
    {
      "job_title": "Senator",
      "org_id": 514
    }
  ]
}
```

Everything related to the user is stored together.

This is called:

> Embedding

---

# The Main Difference

## SQL Thinking

Separate entities and connect them.

```
Users

   |
   |
Positions

   |
   |
Organizations
```

Advantages:

- Less duplication
- Better consistency
- Powerful relationships

---

## NoSQL Thinking

Store things together that are usually read together.

```
User Document

{
 profile,
 positions,
 education
}
```

Advantages:

- Faster reads
- Fewer joins
- Simple access pattern

---

# Relationship Types

Understanding relationships is important when choosing between SQL and NoSQL.

---

# One-to-Many Relationship

Example:

One user has many job positions.

```
User

 |
 |---- Position 1
 |
 |---- Position 2
 |
 |---- Position 3
```

This works well in a document model.

Example:

```json
{
  "name": "Ali",

  "positions": [
    "Developer",
    "Manager",
    "CTO"
  ]
}
```

The positions naturally belong to the user.

---

# Many-to-One Relationship

Example:

Many users belong to one region.

```
         Tehran

        /   |   \

      Ali Sara Reza
```

SQL representation:

```
users

id | name | region_id
---|------|-----------
1  | Ali  | 10
2  | Sara | 10
3  | Reza | 10
```

The region exists once.

---

In NoSQL, you might store:

```json
{
  "name": "Ali",
  "region": "Tehran"
}
```

But now:

```
Tehran
```

is duplicated in many documents.

If the region name changes, many documents must be updated.

---

# Many-to-Many Relationship

This is where SQL becomes very powerful.

Example:

A person can work at many organizations.

An organization has many employees.

```
Person

   *        *

Organizations
```

---

# SQL Solution

Use a relationship table:

```
positions

user_id | org_id
--------|--------
1       | 513
1       | 514
2       | 513
3       | 513
```

Now we can query in both directions.

---

## Find organizations for a person

```sql
SELECT organization
FROM positions
WHERE user_id = 1;
```

---

## Find people in an organization

```sql
SELECT user
FROM positions
WHERE org_id = 513;
```

One relationship table supports both queries.

---

# NoSQL Challenge With Many-to-Many

A document database might store:

## User document

```json
{
  "name": "Obama",

  "organizations": [
    513,
    514
  ]
}
```

---

## Organization document

```json
{
  "name": "White House",

  "employees": [
    1,
    5,
    20
  ]
}
```

---

The relationship exists in two places.

Problem:

If Obama leaves the organization:

You must update:

1. Obama document
2. Organization document

If one update fails:

The data becomes inconsistent.

---

# SQL vs NoSQL Trade-Off

## SQL

Usually prefers:

```
Normalization

Store relationships separately

Use JOINs

Avoid duplication

Strong consistency
```

---

## NoSQL

Often prefers:

```
Denormalization

Store related data together

Avoid JOINs

Duplicate some data

Optimize reads
```

---

# When Should You Use SQL?

## 1. Complex Relationships

Examples:

- Banking systems
- ERP systems
- Accounting systems
- HR systems

Example:

```
Customers

   |

Orders

   |

Payments

   |

Invoices
```

Many connections exist between entities.

---

## 2. Strong Consistency Requirements

Example:

Bank account:

```
Balance = $1000
```

A transaction should never create:

```
Transaction:
-$500

Account:
still $1000
```

The database must keep everything consistent.

---

## 3. Flexible Queries

Example:

Find:

> All customers who bought product X in the last year.

SQL databases are excellent for this type of query.

---

# When Should You Use NoSQL?

## 1. Data Naturally Fits Documents

Example:

User profile:

```json
{
  "name": "Ali",

  "settings": {},

  "preferences": {},

  "history": []
}
```

The data naturally belongs together.

---

## 2. Very Large Scale

Examples:

- Social media platforms
- Large event systems
- Real-time applications

When handling:

```
Millions of writes per second
```

NoSQL systems can scale horizontally more easily.

---

## 3. Mostly Reading Complete Objects

Example:

Movie information:

```json
{
  "title": "Movie",

  "actors": [],

  "reviews": [],

  "recommendations": []
}
```

One document can provide everything needed for the page.

---

# SQL vs NoSQL Comparison

| Feature | SQL | NoSQL |
|---|---|---|
| Data model | Tables | Documents / Key-value / Graph |
| Relationships | Strong relationships | Usually embedded or referenced |
| Normalization | Common | Less common |
| Joins | Supported | Usually avoided |
| Consistency | Strong | Depends on system |
| Scaling | Usually vertical + some horizontal | Designed for horizontal scaling |
| Best for | Complex relationships | Large-scale flexible data |

---

# Important Note

SQL and NoSQL are not strict opposites.

A SQL database can use:

- JSON columns
- Denormalized tables
- Caching

A NoSQL database can use:

- References
- Normalized structures

The choice depends on:

- How data is accessed
- How often data changes
- Performance requirements
- Consistency requirements

---

# Mental Model

## SQL = Organized Library

Books are stored separately:

```
Books

Authors

Categories
```

Relationships connect them.

Very structured and consistent.

---

## NoSQL = Magazine

Everything needed for an article is together:

```
Article

{
 title,
 author,
 images,
 comments
}
```

Fast to retrieve.

---

# Final Rule

The question is not:

> "Is SQL better than NoSQL?"

The real question is:

> "What access patterns does my application need?"

---

# Key Takeaways

- SQL databases model relationships explicitly using tables and joins.
- NoSQL databases often model data around documents and application access patterns.
- SQL usually favors normalization and consistency.
- NoSQL often favors denormalization and read performance.
- Many-to-many relationships are usually easier in relational databases.
- Document databases are powerful when data naturally belongs together.
- The correct choice depends on your application's requirements.

## One-Sentence Summary

> **SQL organizes data around relationships, while NoSQL organizes data around how the application reads and uses the data.**
