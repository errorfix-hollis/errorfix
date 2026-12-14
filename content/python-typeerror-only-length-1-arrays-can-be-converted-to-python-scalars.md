---
error: "TypeError: only length-1 arrays can be converted to Python scalars"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 5, in <module>
      y = math.sqrt(x)
  TypeError: only length-1 arrays can be converted to Python scalars
cat: python
description: "A function that expects a single number (math.sqrt, float(), int(), math.exp) was given a NumPy array with more than one element. Use the vectorized NumPy function or pick one element."
tldr: "Replace `math.*` calls with NumPy's vectorized versions (`np.sqrt(x)`, `np.exp(x)`), convert with `x.astype(float)` instead of `float(x)`, or select one element first (`float(x[0])`, `x.item()`)."
keywords: numpy only length-1 arrays can be converted to python scalars only size-1 arrays only 0-dimensional arrays math.sqrt float int astype vectorize
related: [python-valueerror-truth-value-of-an-array-with-more-than-one-element-is-ambiguous, python-valueerror-setting-an-array-element-with-a-sequence, python-typeerror-float-object-cannot-be-interpreted-as-an-integer]
---
## What it means

Python's built-in `float()`, `int()`, `complex()` and everything in the `math` module work on **one number**. When you pass a NumPy array, NumPy tries to turn it into a single Python scalar. That only works if the array holds exactly one value; with more it raises this `TypeError`.

```python
import math
import numpy as np

x = np.array([1.0, 4.0, 9.0])
math.sqrt(x)   # TypeError: only length-1 arrays can be converted to Python scalars
float(x)       # same error
```

Depending on your NumPy version the wording differs: older 1.x releases say `only size-1 arrays can be converted to Python scalars`, and the newest releases say `only 0-dimensional arrays can be converted to Python scalars` (they no longer accept `float(np.array([1.0]))` either). The fixes are the same.

## Cause 1: using `math` functions on arrays

`math.sqrt`, `math.exp`, `math.log`, `math.sin` etc. are scalar-only. NumPy has an element-wise version of each:

```python
y = np.sqrt(x)
y = np.exp(x)
y = np.log(x)
y = np.sin(x)
```

This is also much faster than looping in Python.

## Cause 2: converting a whole array with `float()` / `int()`

To change the dtype of every element use `astype`:

```python
x = np.array(["1.5", "2", "3.25"])
x_float = x.astype(float)
counts = np.array([1.9, 2.1]).astype(int)   # truncates toward zero
```

For pandas columns: `df["price"].astype(float)` or `pd.to_numeric(df["price"], errors="coerce")`.

## Cause 3: you meant to get one value

If the array should contain a single value (e.g. the result of a filter), pick it explicitly:

```python
val = x[0]          # first element
val = x.item()      # works only if x has exactly one element
val = float(df.loc[df.id == 7, "price"].iloc[0])
```

If the array unexpectedly has several values, the bug is upstream: your filter matched more rows than you expected. Print `x.shape` to check.

## Cause 4: passing arrays to libraries that expect scalars

Some APIs (e.g. `range()`, `round()` on older code, string formatting with `%d`, `random.uniform`) take one number. Inside a loop over rows, make sure you pass the element, not the column:

```python
# wrong
for i in range(len(df)):
    total += math.floor(df["amount"])
# right
for i in range(len(df)):
    total += math.floor(df["amount"].iloc[i])
# better: vectorized
total = np.floor(df["amount"]).sum()
```

## Cause 5: a custom scalar function

If you wrote a function with `if` statements that only works on one number, apply it element-wise with `np.vectorize` (convenient, not faster than a loop):

```python
def tax(v):
    return v * 0.2 if v > 100 else 0.0

taxes = np.vectorize(tax)(x)
# or, faster:
taxes = np.where(x > 100, x * 0.2, 0.0)
```
