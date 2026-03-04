

# LoRA QKV Projection: Problem Analysis and Solution

## 1. Problem Description

In transformer attention layers, **LoRA (Low-Rank Adaptation)** is applied to the query (Q), key (K), and value (V) projection matrices.

Each projection is adapted using:

[
W_{\text{adapted}} = W_{\text{base}} + \alpha (A @ B)
]

Where:

* `W_base` is the original projection weight matrix of shape `(d_model, d_model)`
* `A` is the low-rank down-projection matrix of shape `(d_model, r)`
* `B` is the low-rank up-projection matrix of shape `(r, d_model)`
* `alpha` is a scaling factor
* `r` is the LoRA rank (typically much smaller than `d_model`)

The goal was to compute adapted Q, K, and V projections correctly using flattened input.

---

## 2. Mathematical Setup

We flatten the input tensor:

```
X shape: (N, d_model)
N = batch_size × seq_len
```

Base weights:

```
Wq, Wk, Wv shape: (d_model, d_model)
```

LoRA adapters:

```
Aq shape: (d_model, r)
Bq shape: (r, d_model)
```

Same applies to K and V.

---

## 3. The Mistake

The incorrect implementation was:

```python
Q = (Wq + alpha * (Aq @ Bq)) @ X
```

This is wrong because matrix multiplication dimensions do not align.

If:

```
Wq shape: (d_model, d_model)
X shape:  (N, d_model)
```

Then:

```
(d_model, d_model) @ (N, d_model)
```

is invalid.

Matrix multiplication requires:

```
(m × n) @ (n × p)
```

But here, the inner dimensions (`d_model` and `N`) do not match.

---

## 4. The Correct Formulation

In transformer implementations, projections are computed as:

[
Q = X @ W_q
]

Therefore, the correct LoRA-adapted projection is:

[
Q = X @ (W_q + \alpha (A_q @ B_q))
]

Which expands to:

[
Q = XW_q + \alpha X(A_q B_q)
]

---

## 5. Efficient Implementation (Best Practice)

Instead of forming the full matrix:

```
Aq @ Bq   → shape (d_model, d_model)
```

We use associativity of matrix multiplication:

[
X (A B) = (X A) B
]

So we compute:

```python
Q = X @ Wq + alpha * (X @ Aq) @ Bq
K = X @ Wk + alpha * (X @ Ak) @ Bk
V = X @ Wv + alpha * (X @ Av) @ Bv
```

### Why This Is Better

* Avoids constructing large `(d_model, d_model)` matrices
* Saves memory
* Reduces compute cost
* Matches how LoRA is implemented in real transformer models
* More numerically stable in practice

---

## 6. Final Correct Function (NumPy Version)

```python
def lora_qkv_projection(
    X,
    Wq, Aq, Bq,
    Wk, Ak, Bk,
    Wv, Av, Bv,
    alpha
):
    Q = X @ Wq + alpha * (X @ Aq) @ Bq
    K = X @ Wk + alpha * (X @ Ak) @ Bk
    V = X @ Wv + alpha * (X @ Av) @ Bv

    return Q, K, V
```

---

## 7. What This Topic Taught Us

### 1️⃣ Matrix Multiplication Order Matters

Even if the math formula looks symmetric, implementation depends on tensor shapes.

---

### 2️⃣ Transformer Linear Layers Use `X @ W`

Not `W @ X`.
Understanding this prevents many silent shape bugs.

---

### 3️⃣ LoRA Is a Low-Rank Weight Update

Instead of training a full `(d_model × d_model)` matrix, we train:

```
(d_model × r) + (r × d_model)
```

Where `r << d_model`.

This dramatically reduces the number of trainable parameters.

---

### 4️⃣ Efficiency Comes from Associativity

Using:

```
X (A B) = (X A) B
```

avoids expensive intermediate matrices.

This idea is fundamental in deep learning optimization.

---

### 5️⃣ Shape Awareness Prevents Bugs

Most deep learning errors come from:

* Wrong tensor orientation
* Incorrect dimension assumptions
* Mixing math notation with implementation order

Understanding shapes deeply is essential when working with transformers.

---

## 8. Final Summary

We fixed the issue by:

* Correcting matrix multiplication order
* Aligning tensor dimensions properly
* Using the efficient LoRA formulation
* Ensuring projections follow transformer conventions

The result is:

[
Q = XW_q + \alpha (X A_q) B_q
]

and similarly for K and V.


