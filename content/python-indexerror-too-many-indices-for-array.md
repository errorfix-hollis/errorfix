---
error: "IndexError: too many indices for array"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 6, in <module>
      print(data[:, 1])
  IndexError: too many indices for array: array is 1-dimensional, but 2 were indexed
cat: python
description: "You indexed a NumPy array with more dimensions than it has, e.g. `arr[:, 1]` on a 1-D array. Usually the data loaded as 1-D (ragged rows, a single row, or a structured array) when you expected 2-D."
tldr: "Print `arr.shape` and `arr.ndim` before indexing. If it's 1-D, use `arr[1]`, or reshape it: `arr.reshape(-1, 1)` (one column) or `np.atleast_2d(arr)` (one row). For `np.loadtxt`/`np.genfromtxt` with a single row, pass `ndmin=2`; for structured arrays use field names (`data['col']`)."
keywords: python numpy indexerror too many indices for array array is 1-dimensional but 2 were indexed shape ndim reshape atleast_2d loadtxt genfromtxt ndmin structured array pandas values
related: [python-indexerror-index-0-is-out-of-bounds-for-axis-0-with-size-0, python-valueerror-expected-2d-array-got-1d-array, python-valueerror-setting-an-array-element-with-a-sequence]
---
## What it means

Each comma-separated index in `arr[i, j]` addresses one dimension. A 1-D array accepts one index; `arr[:, 1]` asks for two. The message tells you how many dimensions the array really has.

Always start by checking:

```python
print(arr.shape, arr.ndim, arr.dtype)
```

## Cause 1: the array is 1-D when you expected rows and columns

```python
import numpy as np
arr = np.array([10, 20, 30])
arr[:, 0]    # IndexError
arr[0]       # 10
```

**Fix:** index with the right number of dimensions, or reshape to 2-D:

```python
col = arr.reshape(-1, 1)   # shape (3, 1): one column
row = np.atleast_2d(arr)   # shape (1, 3): one row
col[:, 0]
```

## Cause 2: a file with only one row (loadtxt / genfromtxt)

`np.loadtxt` squeezes a single-row file to 1-D, so code that works on larger files fails on a small one:

```python
data = np.loadtxt("one_line.csv", delimiter=",")  # shape (4,)
data[:, 1]                                          # IndexError

data = np.loadtxt("one_line.csv", delimiter=",", ndmin=2)  # shape (1, 4)
data[:, 1]                                                  # works
```

`np.genfromtxt` accepts `ndmin` in recent NumPy versions; if yours doesn't, wrap the result with `np.atleast_2d`.

## Cause 3: structured arrays (named columns)

With `dtype=None` and `names=True`, `genfromtxt` returns a 1-D *structured* array where each element is a whole row:

```python
data = np.genfromtxt("people.csv", delimiter=",", names=True, dtype=None, encoding="utf-8")
data.shape        # (100,)
data["age"]       # access a column by name
data[0]["name"]   # one row, one field
```

Don't use `data[:, 1]` on these.

## Cause 4: ragged rows became an object array

Rows of different lengths can't form a 2-D array. Recent NumPy raises `ValueError: setting an array element with a sequence. The requested array has an inhomogeneous shape` unless you pass `dtype=object`, which gives a 1-D array of lists:

```python
arr = np.array([[1, 2], [3]], dtype=object)
arr.shape   # (2,)
```

**Fix:** make all rows the same length (pad or drop), or keep the data as a list of lists.

## Cause 5: pandas, images and model outputs

- `df["col"].values` / `.to_numpy()` is 1-D; use `df[["a", "b"]].to_numpy()` for 2-D.
- A grayscale image loaded with OpenCV or PIL is 2-D (`h, w`), so `img[:, :, 0]` fails; colour images are 3-D. Check `img.ndim` or convert to RGB first.
- Model predictions are often 1-D (`(n,)`), not `(n, 1)`. Use `pred[i]` or `pred.reshape(-1, 1)`.

## Cause 6: a plain list or scalar

A Python list doesn't support `lst[:, 1]` either (that raises `TypeError: list indices must be integers or slices, not tuple`). Convert with `np.asarray(lst)`. If `arr` is a 0-D array or a NumPy scalar, `arr[0]` gives the same IndexError; check what the function you called actually returned.
