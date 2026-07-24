# Understanding SLI, SLO, and SLA

## Overview

The three terms are closely related:

- **SLI (Service Level Indicator)** → What you **measure**
- **SLO (Service Level Objective)** → What you **aim to achieve**
- **SLA (Service Level Agreement)** → What you **promise to customers**

A simple way to remember them is:

> **SLI = Measurement**  
> **SLO = Goal**  
> **SLA = Promise**

---

# 1. SLI (Service Level Indicator)

## Definition

An **SLI** is a measurable metric that tells you how your service is performing.

It answers:

> **"How is the system performing right now?"**

### Examples

- API availability
- API latency
- Error rate
- Success rate
- Throughput (requests per second)

### Example

Suppose your API handled **100,000 requests** today.

- Successful requests: **99,200**
- Failed requests: **800**

Success Rate:

```text
99,200 / 100,000 = 99.2%
```

The **99.2% success rate** is an **SLI**.

---

# 2. SLO (Service Level Objective)

## Definition

An **SLO** is the target or objective that your engineering team wants to achieve.

It answers:

> **"How good should our service be?"**

### Examples

- Availability ≥ 99.9%
- Error rate < 1%
- 95% of requests should complete within 200 ms

### Example

Your team decides:

```text
Success Rate ≥ 99.9%
```

Now compare:

Measured (SLI):

```text
99.2%
```

Target (SLO):

```text
99.9%
```

Since:

```text
99.2% < 99.9%
```

The SLO has been missed, so engineers should investigate and improve reliability.

---

# 3. SLA (Service Level Agreement)

## Definition

An **SLA** is a formal agreement with customers.

It answers:

> **"What do we promise our customers?"**

Unlike an SLO, an SLA usually includes consequences if the promise is not met.

### Example

A cloud provider promises:

```text
99.5% monthly uptime
```

If uptime falls below that value, customers receive:

- Service credits
- Refunds
- Other compensation

This is an **SLA**.

---

# Relationship Between Them

```text
              Measure
                 │
                 ▼
      SLI = 99.95% Availability

                 │
        Compare against target

                 ▼
      SLO = 99.90% Availability

                 │
      Promise customers

                 ▼
      SLA = 99.50% Availability
```

Notice that:

```
SLI → Measured value
SLO → Internal engineering goal
SLA → External customer commitment
```

Usually:

```
SLI > SLO > SLA
```

Example:

| Metric | Value |
|---------|------:|
| SLI | 99.95% |
| SLO | 99.90% |
| SLA | 99.50% |

The SLO is often stricter than the SLA to provide a safety margin before violating customer commitments.

---

# Why Do We Need Them?

Imagine you operate an API used by thousands of customers.

You need to answer questions like:

- Is the service healthy?
- Are users experiencing problems?
- Should engineers investigate?
- Are we fulfilling customer commitments?

SLI, SLO, and SLA provide objective answers to these questions.

---

# Step 1 — Measure the System (SLI)

First, collect metrics.

Example metrics:

- Response time
- Error rate
- Availability
- Success rate

Example:

```text
100,000 requests

99,200 succeeded

Success Rate = 99.2%
```

This measured value is an SLI.

Without SLIs, you have no objective way to evaluate service performance.

---

# Step 2 — Define Reliability Goals (SLO)

Next, decide what "good enough" means.

Example:

```text
Success Rate ≥ 99.9%
```

Now compare:

```text
SLI = 99.2%

SLO = 99.9%
```

Since the SLI is below the SLO, the service is not meeting its internal reliability target.

---

# Step 3 — Guide Engineering Decisions

SLOs help prioritize engineering work.

Example:

Users request new features.

However:

```text
Current Success Rate = 99.2%

Target = 99.9%
```

Instead of developing new features, the team first improves reliability until the SLO is satisfied.

SLOs help balance:

- Building new functionality
- Maintaining system reliability

---

# Step 4 — Trigger Alerts

Monitoring systems continuously compare SLIs against SLOs.

Example:

Normal availability:

```text
99.95%
```

Suddenly:

```text
98%
```

Monitoring tools generate alerts such as:

```text
API latency exceeded threshold

Error rate above objective

Availability below SLO
```

Engineers investigate before users experience widespread issues.

---

# Step 5 — Fulfill Customer Commitments (SLA)

Customers care about the promised service level.

Suppose the SLA states:

```text
99.5% monthly uptime
```

At the end of the month:

Actual uptime:

```text
99.8%
```

Everything is fine.

If uptime becomes:

```text
99.2%
```

The SLA has been violated.

Possible consequences:

- Refunds
- Service credits
- Contractual penalties
- Customer communication

---

# Real-World Example (AI API)

Suppose you operate an AI inference API.

## SLIs

Measure:

- Average response latency
- Availability
- Error rate
- Token generation speed

Example:

```text
Availability = 99.93%

Average latency = 1.3 seconds

Error rate = 0.4%
```

---

## SLOs

Engineering targets:

```text
Availability ≥ 99.9%

95% of requests < 2 seconds

Error rate < 0.5%
```

Monitoring systems continuously compare the SLIs with these objectives.

---

## SLA

Enterprise customer agreement:

```text
99.5% monthly uptime

If violated:
Customers receive service credits.
```

---

# Typical Workflow

```text
Users
   │
   ▼
Application
   │
   ▼
Collect Metrics
(SLIs)
   │
   ▼
Compare with Targets
(SLOs)
   │
   ├──────────────► Healthy
   │                  │
   │                  ▼
   │              Continue Operating
   │
   ▼
Below Target
   │
   ▼
Send Alerts
   │
   ▼
Engineers Investigate
   │
   ▼
If Customer Promise (SLA) is Broken
   │
   ▼
Provide Compensation
```

---

# School Analogy

Suppose you take an exam.

### SLI

Your actual score:

```text
92
```

### SLO

Your personal goal:

```text
90
```

### SLA

Your promise:

```text
"If I score below 80,
I won't play video games."
```

Relationship:

```text
SLI = Actual Result

SLO = Personal Goal

SLA = Promise with Consequences
```

---

# Summary

| Term | Meaning | Question It Answers | Example |
|------|---------|---------------------|---------|
| **SLI** | Measurement | How is the service performing? | Availability = 99.95% |
| **SLO** | Internal target | How good should the service be? | Availability ≥ 99.9% |
| **SLA** | Customer agreement | What have we promised customers? | 99.5% uptime or service credits |

---

# Key Takeaways

- **SLI** tells you **what is happening**.
- **SLO** tells you **what level of performance you expect**.
- **SLA** tells customers **what you guarantee and what happens if you fail**.

In practice:

1. Measure the service (**SLI**).
2. Compare measurements to your objectives (**SLO**).
3. If customer promises (**SLA**) are violated, compensate customers according to the agreement.
