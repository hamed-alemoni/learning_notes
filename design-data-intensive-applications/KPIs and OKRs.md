# Understanding KPIs and OKRs

## Overview

KPIs and OKRs are closely related, but they answer different questions.

- **KPIs** answer:
  > **"How are we performing?"**

- **OKRs** answer:
  > **"What are we trying to achieve?"**

Think of a road trip.

```
Destination
        ↓
      OKR

Speed, Fuel, Engine Health
        ↓
      KPIs
```

The OKR tells you **where you want to go**.

The KPIs tell you **how well the journey is going**.

---

# What is a KPI?

**KPI (Key Performance Indicator)** is a measurable metric that tracks the ongoing health or performance of a business, team, or system.

Examples:

| Area | KPI |
|------|-----|
| Website | Uptime (%) |
| Sales | Monthly Revenue |
| Customer Support | Average Response Time |
| Database | Query Latency |
| DevOps | Deployment Frequency |

KPIs are monitored continuously.

Example:

```
API Availability

99.98%
```

The goal is usually to keep this metric healthy over time.

---

# What is an OKR?

**OKR (Objectives and Key Results)** is a goal-setting framework.

It consists of two parts:

## Objective

Describes **what you want to achieve**.

Objectives are:

- Qualitative
- Inspirational
- Easy to understand

Example:

> Improve user experience.

---

## Key Results

Key Results define **how success will be measured**.

They are:

- Quantitative
- Specific
- Measurable

Example:

- Reduce page load time from **3s → 1.5s**
- Increase user retention from **60% → 75%**
- Reduce crash rate below **0.1%**

If the Key Results are achieved, the Objective has likely been achieved as well.

---

# KPI vs OKR

## KPI

Measures current performance.

```
Current Uptime

99.99%
```

It tells you how healthy the system is.

---

## OKR

Defines a future goal.

```
Objective

↓

Become the fastest e-commerce platform.

↓

Key Results

Reduce checkout time from 10s → 4s.
```

It tells you where you want to go.

---

# Startup Example

Suppose you are building an AI Resume Analyzer.

---

## KPI

```
Monthly Active Users

10,000
```

This measures how the product is currently performing.

---

## OKR

### Objective

Increase product adoption.

### Key Results

- Increase Monthly Active Users from **10,000 → 20,000**
- Increase daily signups by **50%**
- Increase referral rate to **15%**

The KPIs describe today's health.

The OKRs describe tomorrow's goals.

---

# Can a KPI Become a Key Result?

Yes.

Example:

Current KPI:

```
Customer Satisfaction

85%
```

For months, the company simply monitors this metric.

Now leadership decides:

> We want to improve customer satisfaction.

The KPI becomes part of an OKR.

Objective:

```
Delight our customers.
```

Key Result:

```
Increase Customer Satisfaction

85% → 92%
```

The same metric is now used to measure progress toward a strategic objective.

---

# How KPIs and OKRs Work Together

```
Vision

↓

Strategy

↓

OKRs

↓

Projects / Initiatives

↓

KPIs
```

- OKRs drive improvement.
- KPIs monitor ongoing performance.

---

# Software Engineering Example

Suppose your team manages an API.

## KPIs

- API uptime: **99.98%**
- Average latency: **120 ms**
- Error rate: **0.3%**

These are monitored continuously.

---

## Quarterly OKR

### Objective

Provide the fastest API experience.

### Key Results

- Reduce latency from **120 ms → 70 ms**
- Reduce error rate below **0.1%**
- Increase customer satisfaction from **4.2 → 4.7**

---

# When Should You Use Each?

Use KPIs when you want to:

- Monitor ongoing performance
- Detect operational problems
- Measure long-term trends

Use OKRs when you want to:

- Set ambitious goals
- Align teams
- Drive improvement
- Focus work during a quarter or year

---

# Mental Model

Imagine running a restaurant.

### KPI

```
Average Customer Rating

4.3 / 5
```

This tells you how well you're doing today.

---

### OKR

Objective:

Become the highest-rated restaurant in town.

Key Results:

- Increase rating from **4.3 → 4.8**
- Reduce wait time from **20 → 10 minutes**
- Increase repeat customers by **30%**

---

# KPI vs OKR Comparison

| Feature | KPI | OKR |
|----------|-----|------|
| Stands for | Key Performance Indicator | Objectives and Key Results |
| Purpose | Measure ongoing performance | Define and achieve goals |
| Focus | Current health | Future improvement |
| Time Horizon | Continuous | Quarterly or yearly |
| Structure | Single metric | Objective + multiple Key Results |
| Example | API Uptime = 99.99% | Objective: Improve reliability; KR: Increase uptime from 99.9% → 99.99% |

---

# Understanding Key Results

One of the most common questions about OKRs is:

> **Are Key Results predefined, or are they discovered while working?**

The answer is:

> **Key Results are defined before the work begins. They are achieved (or not) during execution.**

---

# The OKR Lifecycle

```
Choose an Objective

↓

Define Key Results

↓

Execute Projects

↓

Measure Progress

↓

Review Results
```

Key Results are decided **upfront**.

They serve as the success criteria for the Objective.

---

# Example

## Step 1 — Define the Objective

```
Become the easiest AI resume platform for job seekers.
```

This is inspiring but not measurable.

---

## Step 2 — Define the Key Results

Before any work starts, the team agrees on measurable outcomes.

- Increase retention from **40% → 60%**
- Reduce analysis time from **15s → 5s**
- Increase NPS from **30 → 50**

These become the Key Results.

---

## Step 3 — Execute Initiatives

Now teams begin working.

Possible initiatives:

- Optimize backend performance
- Improve UI/UX
- Cache AI responses
- Upgrade infrastructure

Notice:

These are **not** Key Results.

They are **initiatives** that are expected to improve the Key Results.

---

# Relationship Between Objectives, Key Results, and Tasks

```
Objective

↓

Key Results

↓

Initiatives / Projects

↓

Daily Tasks
```

Example:

```
Objective

Become the easiest AI resume platform.

↓

Key Result

Reduce analysis time from 15s → 5s.

↓

Initiatives

- Optimize database queries
- Add caching
- Upgrade GPU servers

↓

Tasks

- Implement Redis
- Rewrite slow SQL queries
- Benchmark AI inference
```

---

# What Happens If You Miss a Key Result?

Missing a Key Result does **not** necessarily mean failure.

Many organizations intentionally set ambitious Key Results.

Example:

Target:

```
Increase signups by 50%
```

Actual:

```
Increase signups by 42%
```

Although the target was missed, the company still achieved significant improvement.

At the end of the quarter:

- Review progress
- Learn what worked
- Define new OKRs

---

# Common Mistake

People often confuse **activities** with **results**.

### ❌ Incorrect

Objective:

Improve reliability.

Key Results:

- Implement monitoring
- Migrate to Kubernetes
- Hire two DevOps engineers

These are activities.

---

### ✅ Correct

Objective:

Improve reliability.

Key Results:

- Increase uptime from **99.5% → 99.95%**
- Reduce incident response time from **30 min → 10 min**
- Reduce production incidents by **40%**

Monitoring, Kubernetes, and hiring become initiatives that help achieve these measurable outcomes.

---

# Rule of Thumb

Ask yourself:

> **Is this something we do, or is it a measurable outcome?**

If it is:

- Something the team **does** → Initiative / Task
- A measurable improvement → Key Result

---

# Key Takeaways

- KPIs measure ongoing performance.
- OKRs define future goals.
- Objectives describe **what** you want to achieve.
- Key Results define **how success is measured**.
- Key Results are defined before work begins.
- Projects and tasks are chosen to achieve the Key Results.
- KPIs can become Key Results when improving a KPI becomes a strategic objective.
- Activities are **not** Key Results; measurable outcomes are.

---

# One-Sentence Summary

> **KPIs tell you how healthy your business is today, OKRs define where you want to go tomorrow, and Key Results are the measurable outcomes you define upfront to determine whether you've achieved your Objective.**
