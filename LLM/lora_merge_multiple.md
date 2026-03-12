# LoRA Merge Multiple — Problem Analysis and Fix

## 1. Problem Overview

In many machine learning workflows, particularly when working with **LoRA (Low-Rank Adaptation)** adapters, it is common to combine multiple adapters into a single update. Each adapter represents a low-rank update to a model weight matrix.

Given several LoRA adapters and corresponding weights, the task is to compute a **weighted merge of their updates**.

Each LoRA adapter consists of two matrices:

* **Aᵢ** with shape `(out_dim, rankᵢ)`
* **Bᵢ** with shape `(rankᵢ, in_dim)`

The update produced by one adapter is:

```
Aᵢ @ Bᵢ
```

To combine multiple adapters, we compute a weighted sum of these updates.

---

## 2. Mathematical Formulation

Given:

* Adapters:
  `[(A1, B1), (A2, B2), ..., (AN, BN)]`
* Weights:
  `[w1, w2, ..., wN]`

The merged update is defined as:

```
merged_update = Σ (wi * (Ai @ Bi))
```

Where:

* `Ai @ Bi` produces a matrix of shape `(out_dim, in_dim)`
* All adapters must share the same `out_dim` and `in_dim`
* The ranks (`rankᵢ`) may differ between adapters

The final result must be a **NumPy array of shape `(out_dim, in_dim)`**.

---

## 3. Initial Implementation

The first implementation attempted to compute the merge using `np.sum`:

```python
def lora_merge_multiple(adapters, weights):
    import numpy as np
    merged_update = np.sum([w * (a @ b) for w, (a, b) in zip(weights, adapters)])
    return merged_update
```

This implementation created a list of matrices:

```
[
 w1 * (A1 @ B1),
 w2 * (A2 @ B2),
 ...
]
```

However, it used `np.sum()` **without specifying an axis**.

---

## 4. The Problem

When `np.sum()` is called **without an axis**, NumPy sums **all elements of the array**, collapsing the result into a **scalar**.

Example behavior:

```
np.sum([[1,2],[3,4]]) → 10
```

In our case:

1. The list of matrices is internally converted into a 3D array with shape:

```
(N, out_dim, in_dim)
```

2. Calling:

```
np.sum(array)
```

causes NumPy to sum **every element in the entire tensor**, producing a **single number** instead of a matrix.

As a result:

```
merged_update.shape → ()
```

This caused the test failure:

```
Expected shape: (4,3)
Actual shape: ()
```

---

## 5. Root Cause

The mistake was **not specifying the axis along which matrices should be combined**.

We needed to sum **across adapters**, not across every element.

The adapters dimension corresponds to **axis = 0** in the stacked array.

---

## 6. Correct Solution

The fix is to sum along the **adapter dimension** using:

```
axis = 0
```

Correct implementation:

```python
def lora_merge_multiple(adapters, weights):
    import numpy as np

    merged_update = np.sum(
        [w * (A @ B) for (A, B), w in zip(adapters, weights)],
        axis=0
    )

    return merged_update
```

---

## 7. Why `axis=0` Works

After stacking the matrices, NumPy interprets the structure as:

```
shape = (N, out_dim, in_dim)
```

Where:

* axis 0 → adapters
* axis 1 → rows
* axis 2 → columns

Using:

```
np.sum(..., axis=0)
```

means:

> Sum across adapters while keeping the row and column structure intact.

Visually:

```
Adapter 1
[...matrix...]

Adapter 2
[...matrix...]

Adapter 3
[...matrix...]
----------------
Element-wise sum
```

Result:

```
(out_dim, in_dim)
```

which matches the required output.

---

## 8. Example

Given:

```python
A1 = np.ones((4, 2))
B1 = np.ones((2, 3))

A2 = np.ones((4, 2))
B2 = np.ones((2, 3))

weights = [0.5, 0.5]
```

Each adapter produces:

```
A @ B = matrix of 2s (shape 4×3)
```

Merged update:

```
0.5 * (A1 @ B1) + 0.5 * (A2 @ B2)
```

Result:

```
[[2 2 2]
 [2 2 2]
 [2 2 2]
 [2 2 2]]
```

Shape:

```
(4,3)
```

---

## 9. Alternative (More Explicit Implementation)

A clearer implementation avoids creating a temporary list:

```python
def lora_merge_multiple(adapters, weights):
    import numpy as np

    out_dim = adapters[0][0].shape[0]
    in_dim = adapters[0][1].shape[1]

    merged_update = np.zeros((out_dim, in_dim))

    for (A, B), w in zip(adapters, weights):
        merged_update += w * (A @ B)

    return merged_update
```

This approach directly accumulates the weighted updates and can be easier to understand.

---

## 10. Conclusion

The issue occurred because `np.sum()` without specifying an axis collapses the entire array into a scalar. By summing along `axis=0`, we correctly combine the adapter matrices while preserving their shape. This produces the expected merged LoRA update matrix of size `(out_dim, in_dim)`.
