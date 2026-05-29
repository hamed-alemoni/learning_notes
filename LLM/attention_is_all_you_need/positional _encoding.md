## Positional Encoding — Summary & Explanation

### The Problem

Transformers do **not** process tokens sequentially like RNNs.

So if the input is:

```python
["I", "love", "AI"]
```

the model does not automatically know:

* `"I"` is first
* `"love"` is second
* `"AI"` is third

Without extra information, token order is lost.

To fix this, Transformers add a **positional encoding vector** to each token embedding.

---

# The Formula

For every position `pos` and embedding dimension `i`:

Even dimensions:

PE(pos,2i)=\sin\left(\frac{pos}{10000^{2i/d_{model}}}\right)

Odd dimensions:

PE(pos,2i+1)=\cos\left(\frac{pos}{10000^{2i/d_{model}}}\right)

---

# What This Means

* `pos` → token position in the sequence
* `d_model` → embedding size
* even columns use `sin`
* odd columns use `cos`

Example when `d_model = 4`:

| column | function |
| ------ | -------- |
| 0      | sin      |
| 1      | cos      |
| 2      | sin      |
| 3      | cos      |

---

# Goal

Create a matrix:

```python
(seq_len, d_model)
```

Example:

```python
seq_len = 4
d_model = 4
```

Result shape:

```python
(4, 4)
```

Each row = one position encoding.

---

# Step-by-Step Solution

## 1. Create Positions

```python
positions = np.arange(seq_len)[:, np.newaxis]
```

If `seq_len = 4`:

```python
[[0],
 [1],
 [2],
 [3]]
```

Shape:

```python
(4, 1)
```

Why?

Because we want every position to multiply with every frequency later.

---

# 2. Create Even Indices

```python
i = np.arange(0, d_model, 2)
```

If `d_model = 4`:

```python
[0, 2]
```

These are the EVEN dimensions only.

Why only even?

Because:

* even columns → sin
* odd columns → cos

We compute one shared angle matrix first.

---

# 3. Compute Frequency Scaling

```python
angle_rates = 1 / np.power(10000, i / d_model)
```

This creates different frequencies.

Smaller dimensions change fast.
Larger dimensions change slowly.

Example:

```python
[1.0, 0.01]
```

---

# 4. Create the Angle Matrix

```python
angles = positions * angle_rates
```

This is NumPy broadcasting.

Shapes:

```python
positions   -> (4,1)
angle_rates -> (2,)
```

NumPy automatically expands them into:

```python
(4,2)
```

Example result:

```python
[[0.   , 0.   ],
 [1.   , 0.01 ],
 [2.   , 0.02 ],
 [3.   , 0.03 ]]
```

Each row = one position.

---

# 5. Create Output Matrix

```python
pe = np.zeros((seq_len, d_model))
```

Example:

```python
(4,4)
```

Initially:

```python
[[0,0,0,0],
 [0,0,0,0],
 [0,0,0,0],
 [0,0,0,0]]
```

---

# 6. Fill Even Columns with sin

```python
pe[:, 0::2] = np.sin(angles)
```

Meaning:

```python
0::2
```

start at column 0 and jump by 2:

```python
columns 0,2,4,...
```

So:

```python
pe[:,0] = sin(...)
pe[:,2] = sin(...)
```

---

# 7. Fill Odd Columns with cos

```python
pe[:, 1::2] = np.cos(angles)
```

Meaning:

```python
1::2
```

start at column 1 and jump by 2:

```python
columns 1,3,5,...
```

So:

```python
pe[:,1] = cos(...)
pe[:,3] = cos(...)
```

---

# Final Implementation

```python
import numpy as np

def positional_encoding(seq_len, d_model):

    positions = np.arange(seq_len)[:, np.newaxis]

    i = np.arange(0, d_model, 2)

    angle_rates = 1 / np.power(10000, i / d_model)

    angles = positions * angle_rates

    pe = np.zeros((seq_len, d_model))

    pe[:, 0::2] = np.sin(angles)

    pe[:, 1::2] = np.cos(angles)

    return pe.astype(np.float32)
```

---

# Most Important NumPy Ideas Used

## Slicing

```python
0::2
```

→ even indices

```python
1::2
```

→ odd indices

---

# Broadcasting

Shapes:

```python
(4,1) * (2,)
```

becomes:

```python
(4,2)
```

automatically.

This avoids loops and makes the solution fast.

---

# Why Sin & Cos?

They create smooth patterns where:

* nearby positions have similar encodings
* distant positions differ
* the model can learn relative positions

Different frequencies help encode both:

* short-range relationships
* long-range relationships
