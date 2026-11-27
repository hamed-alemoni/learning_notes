```markdown
# Multi-Tenancy

## Overview

**Multi-tenant** means:

> **One software system serves multiple customers (tenants), while keeping each customer's data and configuration separated.**

Think of it like an apartment building.

```text
                 SaaS Application
                       │
        ┌──────────────┼──────────────┐
        ↓              ↓              ↓
     Company A      Company B      Company C
      Tenant         Tenant         Tenant
        │              │              │
     Data A          Data B          Data C
```

All companies use the same application, but Company A must not be able to see Company B's data.

---

# What Is a Tenant?

A **tenant** is usually a customer or organization using your application.

For example, imagine you're building an HR platform:

```text
Tenant 1 = Google
Tenant 2 = Microsoft
Tenant 3 = Amazon
```

Each company may have:

```text
Employees
Jobs
Applications
Recruiters
Reports
```

But their data must remain isolated.

---

# Simple Example

Suppose your database has:

```text
users

id | tenant_id | name
---|-----------|-------
1  | 100       | Ali
2  | 100       | Sara
3  | 200       | John
4  | 200       | Mike
```

Here:

```text
tenant_id = 100 → Company A

tenant_id = 200 → Company B
```

When Company A requests users, your application should effectively execute:

```sql
SELECT *
FROM users
WHERE tenant_id = 100;
```

Company A gets:

```text
Ali
Sara
```

It must never get:

```text
John
Mike
```

---

# Why Do We Need Multi-Tenancy?

Imagine you're building a SaaS product.

Without multi-tenancy, you could deploy a separate application for every customer:

```text
Company A
    ↓
Application A

Company B
    ↓
Application B

Company C
    ↓
Application C
```

With multi-tenancy:

```text
             One Application
                    │
        ┌───────────┼───────────┐
        ↓           ↓           ↓
    Company A   Company B   Company C
```

This allows multiple customers to share the same application infrastructure.

### Benefits

- Lower infrastructure cost
- Easier maintenance
- One deployment can serve all customers
- Easier centralized monitoring
- Easier to scale the application

---

# Three Common Multi-Tenant Architectures

There are several ways to isolate tenant data.

---

# 1. Shared Database, Shared Tables

All tenants use the same database and tables.

```text
Database
   │
   ├── users
   ├── orders
   └── products
```

Every record contains a:

```text
tenant_id
```

Example:

```text
users

id | tenant_id | name
---|-----------|------
1  | A         | Ali
2  | B         | John
3  | A         | Sara
```

## Advantages

- Cheap
- Simple infrastructure
- Easy to scale initially
- Easy to add new tenants

## Disadvantages

You must be extremely careful about data isolation.

For example:

```sql
SELECT * FROM users;
```

could accidentally return users from every tenant.

The application must ensure that queries always filter by the correct `tenant_id`.

---

# 2. Shared Database, Separate Schemas

There is one database, but each tenant gets its own schema.

```text
Database

├── company_a
│   ├── users
│   └── orders
│
├── company_b
│   ├── users
│   └── orders
│
└── company_c
    ├── users
    └── orders
```

## Advantages

- Better isolation than shared tables
- Still uses a shared database infrastructure

## Disadvantages

- More complex to manage
- Schema migrations become more complicated
- A large number of tenants can create management overhead

---

# 3. Separate Database Per Tenant

Each customer gets a separate database.

```text
Company A → Database A

Company B → Database B

Company C → Database C
```

## Advantages

- Strong isolation
- Easier to separate tenant data
- One tenant's database problems are less likely to directly affect another tenant
- Easier to backup/restore individual tenants

## Disadvantages

- More expensive
- More infrastructure
- More complicated database management
- Database migrations become more difficult at large scale

---

# Comparison

| Architecture | Isolation | Cost | Complexity |
|---|---|---|---|
| Shared tables | Low | Low | Low |
| Separate schemas | Medium/High | Medium | Medium |
| Separate databases | High | High | High |

The exact security and isolation characteristics depend on how the system is implemented.

---

# Multi-Tenant vs Single-Tenant

## Single-Tenant

Each customer gets its own application or infrastructure.

```text
Company A → Application A

Company B → Application B

Company C → Application C
```

---

## Multi-Tenant

Multiple customers share the same application.

```text
              Application
                   │
       ┌───────────┼───────────┐
       ↓           ↓           ↓
   Company A   Company B   Company C
```

---

# Real-World Example

Imagine you're building a project-management SaaS.

## Company A

```text
Projects:
- Website
- Mobile App

Users:
- Ali
- Sara
```

## Company B

```text
Projects:
- Banking System
- API

Users:
- John
- Mike
```

Both companies use the same application:

```text
yourapp.com
```

But when Ali logs in:

```text
tenant_id = Company A
```

Every query must only access Company A's data.

The logical flow is:

```text
Ali
 ↓
Company A
 ↓
Company A's Projects
 ↓
Company A's Tasks
```

Ali should never be able to access:

```text
Company B
 ↓
Company B's Projects
 ↓
Company B's Tasks
```

---

# Multi-Tenancy Is More Than Multiple Users

A common misunderstanding is:

> "If multiple users use my application, it's multi-tenant."

Not necessarily.

For example:

```text
10,000 individual users
        ↓
One application
```

This does not necessarily mean the application is multi-tenant.

Instead:

```text
100 Companies
       ↓
Each company has its own users
       ↓
Each company has its own data
       ↓
All use the same application
       ↓
Multi-Tenant
```

The important concept is **independent customers/organizations**.

---

# Tenant Isolation

One of the most important problems in a multi-tenant system is:

> **How do we prevent one tenant from accessing another tenant's data?**

Suppose:

```text
Tenant A
    |
    ├── User 1
    ├── User 2
    └── Project A

Tenant B
    |
    ├── User 3
    ├── User 4
    └── Project B
```

A request from Tenant A should only be allowed to access:

```text
Tenant A's data
```

This concept is called:

> **Tenant isolation**

---

# Typical Request Flow

A simplified multi-tenant request might look like:

```text
User
 ↓
Login
 ↓
Identify Tenant
 ↓
Authenticate User
 ↓
Authorize User
 ↓
Query Tenant's Data
 ↓
Return Response
```

For example:

```text
Ali
 ↓
tenant_id = 100
 ↓
GET /projects
 ↓
WHERE tenant_id = 100
 ↓
Company A projects
```

---

# Important Security Consideration

Tenant isolation must be enforced carefully.

A dangerous implementation would be:

```sql
SELECT *
FROM projects
WHERE id = 123;
```

because it does not verify that project `123` belongs to the current tenant.

A safer query is conceptually:

```sql
SELECT *
FROM projects
WHERE id = 123
  AND tenant_id = 100;
```

Now the project must belong to the current tenant.

The same principle should be applied throughout the application.

---

# Key Takeaways

- **Multi-tenancy** means one application serves multiple independent customers.
- A **tenant** is usually a customer or organization.
- Each tenant must have logically isolated data and access.
- Common architectures include:
  - Shared database + shared tables
  - Shared database + separate schemas
  - Separate database per tenant
- Shared tables are usually cheaper and simpler.
- Separate databases provide stronger isolation but increase operational complexity.
- **Tenant isolation** is one of the most important security concerns in a multi-tenant system.
- Multi-tenancy is common in **SaaS applications**.

---

# Mental Model

Think of a multi-tenant application as an apartment building:

```text
              Apartment Building
                 Application
                      │
        ┌─────────────┼─────────────┐
        ↓             ↓             ↓
     Tenant A      Tenant B      Tenant C
      Apartment     Apartment     Apartment
        │             │             │
      Data A        Data B        Data C
```

Everyone shares the same building, but each tenant has their own private space.

---

# One-Sentence Summary

> **Multi-tenancy means building one application that serves multiple independent customers while keeping each customer's data, configuration, and access logically isolated.**
```
