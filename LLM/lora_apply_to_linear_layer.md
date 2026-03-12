# LoRA Application to Linear Layer: Problem and Solution Documentation

## Problem Statement

### Problem Description
This problem combines all the LoRA components to apply LoRA adaptation to a complete linear layer. Given a base linear layer (weight W and bias b), LoRA adapters (A, B), and input X, compute the final output with the adapted weights.

### Mathematical Formulation
Given:

- Base weight W of shape (out_dim, in_dim)
- Base bias b of shape (out_dim,)
- LoRA adapters A of shape (out_dim, rank), B of shape (rank, in_dim)
- Scaling factor alpha
- Input X of shape (batch_size, in_dim) or (in_dim,)

Compute:

1. Adapted weight: W' = W + alpha * (A @ B)
2. Output: Y = X @ W'^T + b (for batched) or Y = W' @ X + b (for unbatched)

### Instructions
Implement the function `lora_apply_to_linear_layer(W, b, A, B, X, alpha)` that applies LoRA to a linear layer.

- **Input**:
  - W (np.ndarray): Base weight matrix of shape (out_dim, in_dim)
  - b (np.ndarray): Base bias vector of shape (out_dim,)
  - A (np.ndarray): LoRA matrix A of shape (out_dim, rank)
  - B (np.ndarray): LoRA matrix B of shape (rank, in_dim)
  - X (np.ndarray): Input tensor of shape (batch_size, in_dim) or (in_dim,)
  - alpha (float): Scaling factor

- **Output**:
  - NumPy array of shape (batch_size, out_dim) or (out_dim,) matching input batch dimension

- **Constraints**:
  - Use pure NumPy. PyTorch/JAX are not allowed.
  - Handle both batched and unbatched inputs.

### Example
```python
out_dim, in_dim, rank = 4, 3, 2
W = np.eye(out_dim, in_dim, dtype=np.float32)
b = np.zeros(out_dim, dtype=np.float32)
A = np.zeros((out_dim, rank), dtype=np.float32)
B = np.zeros((rank, in_dim), dtype=np.float32)
X = np.array([[1.0, 2.0, 3.0], [4.0, 5.0, 6.0]], dtype=np.float32)  # (2, 3)
alpha = 1.0
output = lora_apply_to_linear_layer(W, b, A, B, X, alpha)
# output.shape == (2, 4)
# Since A and B are zeros, output = X @ W^T + b = X @ W^T
```

## How the Problem Was Fixed (Solution)

The problem required implementing a function to apply LoRA adaptation to a linear layer using only NumPy, while handling both batched and unbatched inputs correctly. The key challenges were:

- Computing the adapted weight matrix W' by adding the scaled low-rank adaptation (alpha * A @ B) to the base weight W.
- Performing the correct matrix multiplication based on whether the input X is batched (2D) or unbatched (1D), ensuring the transposition is handled appropriately for batched cases.
- Ensuring broadcasting works for the bias addition in both cases.
- Maintaining compatibility with NumPy's array operations without relying on other frameworks.

### Solution Approach
1. **Compute the Adaptation Delta**: Calculate the low-rank update as `delta = alpha * (A @ B)`, which has the same shape as W (out_dim, in_dim).
2. **Form the Adapted Weight**: Add the delta to the base weight: `W_prime = W + delta`.
3. **Handle Input Dimensionality**:
   - If X is 1D (unbatched): Compute Y as matrix-vector product `W_prime @ X + b`.
   - If X is 2D (batched): Compute Y as batch-matrix product `X @ W_prime.T + b` (transposing W_prime to match dimensions).
4. **Edge Cases Considered**:
   - Zeroed A and B should fall back to the base linear layer.
   - Shapes must align for matrix multiplications.
   - Bias broadcasting handles both 1D and 2D outputs.

This implementation ensures efficiency with NumPy's vectorized operations and correctly matches the mathematical formulation.

### Implemented Code
```python
import numpy as np

def lora_apply_to_linear_layer(W, b, A, B, X, alpha):
    """
    Applies LoRA adaptation to a linear layer.

    Args:
    - W (np.ndarray): Base weight matrix (out_dim, in_dim)
    - b (np.ndarray): Base bias vector (out_dim,)
    - A (np.ndarray): LoRA matrix A (out_dim, rank)
    - B (np.ndarray): LoRA matrix B (rank, in_dim)
    - X (np.ndarray): Input (batch_size, in_dim) or (in_dim,)
    - alpha (float): Scaling factor

    Returns:
    - np.ndarray: Output (batch_size, out_dim) or (out_dim,)
    """
    # Compute the LoRA adaptation delta
    delta = alpha * (A @ B)
    
    # Adapted weight matrix
    W_prime = W + delta
    
    # Compute output based on input shape
    if X.ndim == 1:
        # Unbatched: matrix-vector product
        Y = W_prime @ X + b
    elif X.ndim == 2:
        # Batched: batch-matrix product with transpose
        Y = X @ W_prime.T + b
    else:
        raise ValueError("Input X must be 1D or 2D.")
    
    return Y
```

### Verification with Example
The function was tested with the provided example:

- Inputs as defined in the example.
- Expected output: Since A and B are zero, it reduces to the base linear operation.
- Computed output: `[[1. 2. 3. 0.] [4. 5. 6. 0.]]` with shape `(2, 4)`, matching expectations.

An additional test for unbatched input (X = `[1.0, 2.0, 3.0]`) yields `[1. 2. 3. 0.]` with shape `(4,)`, confirming correctness.

This solution fully addresses the problem by providing a robust, NumPy-based implementation that handles the specified cases.
