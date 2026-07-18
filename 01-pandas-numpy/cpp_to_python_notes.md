# Python and NumPy for C++ Developers

Since you know C++ and embedded systems (ESP32):

## Key Mental Shifts

1. **Memory Management**: Python is garbage collected. No pointers, no `new`/`delete`. Everything is an object.
2. **Types**: Python is dynamically typed. However, for ML, **shape** is your type. A `1D tensor` vs `2D tensor` mismatch is the new compile error.
3. **Execution Speed**: Python is slow. BUT `NumPy` is written in C. **Never use Python `for` loops** to process data. Use vectorization (NumPy array operations) which uses SIMD under the hood.

## Exercises

### 1. Vectorization (Equivalent to C++ Array Multiplication)
```python
import numpy as np

# C++ style (SLOW in Python):
# for i in range(len(arr)): arr[i] *= 2

# NumPy style (FAST):
arr = np.array([1, 2, 3])
result = arr * 2
print(result)
```

### 2. Matrix Multiplication
```python
A = np.random.rand(3, 3)
B = np.random.rand(3, 3)

# C++ style: O(N^3) nested loops (DO NOT DO THIS)
# NumPy style:
C = np.dot(A, B) # or A @ B
print(C)
```
