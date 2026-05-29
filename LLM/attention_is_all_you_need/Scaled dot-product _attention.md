# Summary of the Problem and Solution

## Problem

The task was to implement **Scaled Dot-Product Attention**, the core attention mechanism used in Transformer architectures such as GPT and BERT.

The attention mechanism is defined as:

Attention(Q,K,V) = softmax((QKᵀ) / √dₖ)V

The inputs were:

* Q (Queries): shape `(batch, seq_q, d_k)`
* K (Keys): shape `(batch, seq_k, d_k)`
* V (Values): shape `(batch, seq_k, d_v)`
* Optional mask

The function needed to return:

* `output` with shape `(batch, seq_q, d_v)`
* `weights` with shape `(batch, seq_q, seq_k)`

The implementation also needed to support masking and batch processing.

---

# Solution Approach

The attention mechanism was implemented in several steps.

## Step 1 — Compute Attention Scores

The dot product between queries and keys was calculated:

QKᵀ

This measures how strongly each query matches each key.

---

## Step 2 — Scale the Scores

The scores were divided by:

√dₖ

Scaling prevents large values from causing unstable softmax outputs.

---

## Step 3 — Apply Mask

If a mask was provided, large negative values (such as `-1e9`) were added to masked positions so that their softmax probabilities became nearly zero.

This allows the model to ignore:

* padding tokens
* future tokens in causal attention

---

## Step 4 — Apply Softmax

Softmax converted the scaled scores into probabilities.

The resulting attention weights summed to 1 across the key dimension.

---

## Step 5 — Generate Final Output

The attention weights were multiplied by the value matrix:

weights × V

This produced the final context vectors.

---

# Debugging Issue Encountered

During testing, the implementation failed because the output tensor had dtype:

float64

instead of the required:

float32

The issue occurred because:

```python
scores = scores / np.sqrt(dk)
```

`np.sqrt(dk)` produces a float64 value, which caused NumPy to automatically promote the computations to float64.

As a result:

* scores became float64
* weights became float64
* output became float64

The unit tests expected float32 outputs and therefore failed.

---

# Fix Applied

The scaling factor was explicitly converted to float32:

```python
scale = np.float32(np.sqrt(dk))
scores = scores / scale
```

Additionally, the final tensors were explicitly cast to float32:

```python
weights = weights.astype(np.float32)
output = output.astype(np.float32)
```

This ensured:

* correct numerical behavior
* compatibility with the test suite
* consistent tensor data types

---

# Final Outcome

The final implementation successfully:

* computed scaled dot-product attention correctly
* supported masking
* handled batch inputs
* returned tensors with the correct shapes
* preserved float32 precision
* passed all test cases successfully

The completed solution reproduces the same attention mechanism used in modern Transformer-based deep learning models.
