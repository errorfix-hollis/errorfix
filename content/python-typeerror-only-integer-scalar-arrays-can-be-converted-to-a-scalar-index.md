---
error: "TypeError: only integer scalar arrays can be converted to a scalar index"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 8, in <module>
      result = np.concatenate(a, b)
    File "<__array_function__ internals>", line 200, in concatenate
  TypeError: only integer scalar arrays can be converted to a scalar index
cat: python
description: "Something that needs a single integer (an index, an axis, a range bound) received a NumPy array. The two usual causes are `np.concatenate(a, b)` without the tuple, and indexing a plain Python list with a NumPy array."
tldr: "Wrap the arrays in a tuple: `np.concatenate((a, b))`. To index with an array, convert the list first: `np.array(my_list)[idx]`, or use `[my_list[i] for i in idx]`. For a one-element array use `int(arr[0])` or `arr.item()`."
keywords: numpy typeerror only integer scalar arrays can be converted to a scalar index np concatenate tuple list indexing with array range axis int item
related: [python-typeerror-only-length-1-arrays-can-be-converted-to-python-scalars, python-indexerror-too-many-indices-for-array, python-valueerror-setting-an-array-element-with-a-sequence]
---
## What it means

Python asks an object for a plain integer (via `__index__`) when you use it as a list index, a slice bound, a `range()` argument or an `axis=` value. A NumPy array can only answer that if it is a **0-dimensional integer** array. A 1-D array, even with one element, raises this error.

```python
import numpy as np
range(np.array(5))     # OK: 0-d integer array
range(np.array([5]))   # TypeError: only integer scalar arrays ...
```

## Cause 1: `np.concatenate(a, b)` instead of `np.concatenate((a, b))`

`np.concatenate` takes **one** sequence of arrays; its second positional argument is `axis`. Passing `b` as the second argument makes NumPy try to use an array as the axis number:

```python
a = np.array([1, 2])
b = np.array([3, 4])

np.concatenate(a, b)       # TypeError
np.concatenate((a, b))     # array([1, 2, 3, 4])
np.concatenate([a, b], axis=0)
```

The same applies to `np.vstack`, `np.hstack` and `np.stack`: pass a tuple or list of arrays.

## Cause 2: indexing a Python list with a NumPy array

NumPy arrays support "fancy indexing" with an array of indices; Python lists don't:

```python
names = ["a", "b", "c", "d"]
idx = np.array([0, 2])

names[idx]                     # TypeError
np.array(names)[idx]           # array(['a', 'c'], dtype='<U1')
[names[i] for i in idx]        # ['a', 'c']
```

This often appears after `np.argsort`, `np.where` or `np.random.choice`, which return arrays:

```python
order = np.argsort(scores)
top = [labels[i] for i in order[::-1][:5]]
```

`np.where` returns a tuple of arrays, so use `np.where(cond)[0]` to get the index array.

## Cause 3: a one-element array where a number is expected

Shapes like `(1,)` sneak in from slicing or model outputs:

```python
n = arr[:1]          # shape (1,), not a scalar
for i in range(n):   # TypeError
```

Convert explicitly:

```python
n = int(arr[0])      # or arr.item()
```

`arr.item()` works for any array with exactly one element and returns a native Python number.

## Cause 4: a float array used as an index

If the array has a float dtype (e.g. after division), indexing a NumPy array raises a related error: `IndexError: arrays used as indices must be of integer (or boolean) type`. Cast it:

```python
idx = (positions / step).astype(int)
values = data[idx]
```

## How to find the culprit

Print the type and shape of every value on the failing line:

```python
print(type(x), getattr(x, "shape", None), getattr(x, "dtype", None))
```

Whatever shows up as `numpy.ndarray` with shape `(n,)` in a place that needs one integer is the one to fix.
