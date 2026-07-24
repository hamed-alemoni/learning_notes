# Understanding ORM (Object-Relational Mapping)

## Overview

Applications are typically written using **objects**, while relational databases store data in **tables**.

This creates a mismatch:

- Applications work with **objects**
- Databases work with **rows and columns**

An **ORM (Object-Relational Mapping)** bridges this gap by automatically converting between objects and database records.

A simple way to remember it:

> **ORM = A translator between your programming language and your relational database.**

---

# The Problem ORM Solves

Imagine you have a database table called `users`.

| id | name | age |
|----|------|-----|
| 1 | Alice | 25 |
| 2 | Bob | 30 |

Your application, however, is written in Python.

Naturally, you represent a user as an object:

```python
class User:
    def __init__(self, id, name, age):
        self.id = id
        self.name = name
        self.age = age
```

Notice the mismatch:

```
Application
    │
    ▼
Objects

Database
    │
    ▼
Tables
```

How do you convert between them?

Without an ORM, **you have to do this conversion manually**.

---

# Without an ORM

Suppose you want all users older than 18.

You write SQL:

```sql
SELECT id, name, age
FROM users
WHERE age > 18;
```

The database returns:

```text
[
    (1, "Alice", 25),
    (2, "Bob", 30)
]
```

Now you must manually create Python objects:

```python
users = []

for row in rows:
    users.append(User(row[0], row[1], row[2]))
```

Every query requires similar mapping logic.

---

# Enter ORM

ORM stands for:

- **Object**
- **Relational**
- **Mapping**

Let's examine each part.

---

# Object

Objects are instances of classes in your programming language.

Example:

```python
User(
    id=1,
    name="Alice",
    age=25
)
```

---

# Relational

Relational databases organize information into tables.

```
users

+----+-------+-----+
| id | name  | age |
+----+-------+-----+
| 1  | Alice | 25  |
+----+-------+-----+
```

---

# Mapping

ORM creates a mapping between:

```
Python Object
      ⇅
Database Row
```

Instead of writing conversion code yourself, the ORM performs it automatically.

---

# How ORM Works

Suppose you define a model:

```python
class User(Model):
    id = IntegerField()
    name = CharField()
    age = IntegerField()
```

The ORM understands that:

```
Python Class
      ⇅
Database Table
```

and

```
User.name
      ⇅
users.name
```

Every object attribute corresponds to a database column.

---

# Creating Data

## Without ORM

```sql
INSERT INTO users(name, age)
VALUES ('Alice', 25);
```

---

## With ORM

```python
User(name="Alice", age=25).save()
```

Internally, the ORM generates:

```sql
INSERT INTO users(name, age)
VALUES ('Alice', 25);
```

---

# Reading Data

## Without ORM

```sql
SELECT *
FROM users
WHERE age > 18;
```

---

## With ORM

```python
User.objects.filter(age__gt=18)
```

Internally, the ORM generates:

```sql
SELECT *
FROM users
WHERE age > 18;
```

---

# Updating Data

## Without ORM

```sql
UPDATE users
SET age = 26
WHERE id = 1;
```

---

## With ORM

```python
user = User.objects.get(id=1)
user.age = 26
user.save()
```

The ORM generates the appropriate SQL automatically.

---

# Deleting Data

## Without ORM

```sql
DELETE
FROM users
WHERE id = 1;
```

---

## With ORM

```python
user.delete()
```

Again, the ORM translates this into SQL.

---

# Visualizing the Process

```
Application

User(name="Alice")

        │

        ▼

      ORM

        │

        ▼

INSERT INTO users ...
```

The application never communicates directly with SQL.

The ORM acts as the translator.

---

# Why Is It Called "Mapping"?

Think of the ORM as maintaining a dictionary between object attributes and database columns.

```
Python Object

id
name
age

      ⇅

Database Row

id
name
age
```

Each attribute maps directly to a corresponding column.

---

# ORM Does More Than Generate SQL

Modern ORMs provide many additional features.

Common capabilities include:

- Object creation
- Query building
- Relationships
- Validation
- Database migrations
- Transactions
- Connection management
- Lazy loading
- Eager loading
- Caching (in some ORMs)

---

# Relationships

Suppose:

- One user can have many posts.

Instead of manually writing SQL joins, you can write:

```python
user.posts.all()
```

The ORM automatically retrieves the related records.

---

# Popular ORMs

| Language | ORM |
|----------|-----|
| Python | Django ORM |
| Python | SQLAlchemy |
| Java | Hibernate |
| C# | Entity Framework |
| Ruby | ActiveRecord |
| PHP | Eloquent (Laravel) |

Although the syntax differs, every ORM solves the same problem.

---

# Advantages

## 1. Less SQL

Instead of writing:

```sql
SELECT *
FROM users
WHERE age > 18;
```

You write:

```python
User.objects.filter(age__gt=18)
```

The ORM generates the SQL automatically.

---

## 2. More Readable Code

Database operations resemble normal object manipulation.

This makes application code easier to understand.

---

## 3. Database Independence

Many ORMs support multiple database systems.

The same application code may work with:

- PostgreSQL
- MySQL
- SQLite

The ORM generates database-specific SQL internally.

---

## 4. Higher Developer Productivity

Developers spend less time writing repetitive SQL and object conversion code.

Instead, they focus on business logic.

---

# Disadvantages

## 1. Performance Overhead

The ORM introduces an additional abstraction layer.

This can make some operations slightly slower than carefully optimized SQL.

---

## 2. Complex Queries

Very advanced SQL queries can sometimes be easier to write directly than through ORM APIs.

---

## 3. Hidden SQL

Every ORM operation eventually generates SQL.

Developers who ignore this may accidentally create inefficient queries.

A well-known example is the **N+1 Query Problem**, where an application executes many unnecessary database queries.

---

# When Should You Use an ORM?

ORMs are an excellent choice for:

- CRUD applications
- REST APIs
- Web applications
- Administrative dashboards
- Most business software

You may prefer raw SQL when:

- Maximum performance is required.
- Complex reporting or analytics queries are needed.
- Database-specific features must be used directly.

---

# Mental Model

Think of an ORM as a translator.

```
Your Application
        │
        ▼
Objects
        │
        ▼
      ORM
        │
        ▼
SQL
        │
        ▼
Relational Database
```

The ORM performs two important tasks:

1. Converts objects into SQL queries.
2. Converts SQL query results back into objects.

---

# Summary

| Without ORM | With ORM |
|-------------|----------|
| Write SQL manually | Write object-oriented code |
| Manually convert rows into objects | ORM performs conversion automatically |
| Database operations require SQL knowledge | Database operations resemble normal object manipulation |

---

# Key Takeaways

- **ORM** stands for **Object-Relational Mapping**.
- Applications work with **objects**, while relational databases store **tables**.
- The ORM automatically maps objects to database rows and vice versa.
- It generates SQL behind the scenes, allowing developers to work with familiar programming language constructs instead of writing SQL for every operation.
- Modern ORMs also provide features such as relationships, migrations, validation, transactions, and query building.

**In one sentence:**

> **An ORM allows developers to interact with relational databases using objects instead of writing SQL directly, while automatically translating between the two.**
