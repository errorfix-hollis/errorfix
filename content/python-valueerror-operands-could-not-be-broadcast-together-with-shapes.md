---
error: "ValueError: operands could not be broadcast together with shapes"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 6, in <module>
      c = a + b
  ValueError: operands could not be broadcast together with shapes (3,) (4,)
cat: python
description: "NumPy tried to combine two arrays element-wise, but their shapes are incompatible under broadcasting rules. Either the data has a size mismatch, or one array needs an extra axis or a transpose."
tldr: "Print both `.shape`s. Trailing dimensions must be equal or 1. Fix the size mismatch, add an axis with `a[:, None]` or `a.reshape(-1, 1)`, or transpose. If you meant matrix multiplication, use `a @ b` instead of `a * b`."
keywords: python numpy valueerror operands could not be broadcast together with shapes broadcasting reshape newaxis transpose matrix multiplication @ dot shape mismatch
related: [python-valueerror-setting-an-array-element-with-a-sequence, python-valueerror-expected-2d-array-got-1d-array, python-valueerror-length-of-values-does-not-match-length-of-index]
---
## What it means

Element-wise operations (`+ - * / == < np.maximum` ...) need arrays of the same shape, or shapes NumPy can **broadcast**. NumPy compares shapes from the **last** dimension backwards; each pair must be equal, or one of them must be 1 (or missing).

| Shapes | Result |
|---|---|
| `(3,)` and `(3,)` | `(3,)` |
| `(4, 3)` and `(3,)` | `(4, 3)` (row added to each row) |
| `(4, 3)` and `(4, 1)` | `(4, 3)` (column added to each column) |
| `(4, 3)` and `(4,)` | error: 3 vs 4 |
| `(3,)` and `(4,)` | error |

The error lists the shapes involved. Print them where the operation happens:

```python
print(a.shape, b.shape)
```

## Cause 1: the arrays really have different lengths

Off-by-one sizes are common after `np.diff` (returns one element fewer), slicing (`x[1:]` vs `x`), `np.convolve` with `mode="valid"`, or two datasets with different numbers of rows.

```python
x = np.array([0, 1, 3, 6])
dx = np.diff(x)          # shape (3,)
x * dx                   # error: (4,) (3,)
x[1:] * dx               # align explicitly
```

Fix the data so the sizes match; don't reshape until the sizes are right.

## Cause 2: per-row operation on a 2-D array

Subtracting a per-row mean from a `(4, 3)` array:

```python
X = np.random.rand(4, 3)
row_mean = X.mean(axis=1)     # shape (4,)
X - row_mean                  # error: (4,3) (4,)
```

Make it a column so it broadcasts across each row:

```python
X - row_mean[:, None]         # (4,3) - (4,1)
X - X.mean(axis=1, keepdims=True)
```

`keepdims=True` keeps the reduced axis as size 1, which is usually what you want.

## Cause 3: you meant matrix multiplication

`*` is element-wise. For matrix/vector products use `@` (or `np.dot`/`np.matmul`):

```python
A = np.random.rand(4, 3)
B = np.random.rand(3, 2)
A * B      # error: (4,3) (3,2)
A @ B      # shape (4, 2)
```

## Cause 4: transposed data

Data loaded as `(features, samples)` instead of `(samples, features)`, or an image as `(H, W, C)` vs `(C, H, W)`:

```python
img.shape                 # (224, 224, 3)
mean = np.array([0.485, 0.456, 0.406])
img - mean                # works: last dim is 3

chw = img.transpose(2, 0, 1)     # (3, 224, 224)
chw - mean[:, None, None]        # (3,224,224) - (3,1,1)
```

## Cause 5: images or arrays of different sizes

Combining two images with `cv2.addWeighted`, `np.where(mask, a, b)` or `a + b` needs equal height and width. Resize one first:

```python
b = cv2.resize(b, (a.shape[1], a.shape[0]))   # cv2 takes (width, height)
```

## Watch out: `(n,)` vs `(n, 1)` broadcasts silently

The opposite problem: shapes `(5,)` and `(5, 1)` *are* compatible and broadcast to `(5, 5)`, so `y_true - y_pred` can silently produce a 5x5 matrix instead of 5 differences. Flatten both first:

```python
err = y_true.ravel() - y_pred.ravel()
```

Asserting shapes (`assert a.shape == b.shape`) before element-wise math catches both problems.
