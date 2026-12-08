---
error: "IndexError: index 0 is out of bounds for axis 0 with size 0"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 12, in <module>
      first = arr[0]
              ~~~^^^
  IndexError: index 0 is out of bounds for axis 0 with size 0
cat: python
description: "You indexed a NumPy array (or a pandas `.values` array) that is empty. Something upstream (a filter, `np.where`, a file load) returned zero elements."
tldr: "Check the array is not empty before indexing: `if arr.size: first = arr[0]`. Then find why it's empty: print `arr.shape` after each filter step. For `np.where(...)[0][0]` and pandas `df[mask]['col'].values[0]`, handle the no-match case explicitly."
keywords: python numpy indexerror index 0 is out of bounds for axis 0 with size 0 empty array np.where pandas values[0] filter no match shape size axis 1
related: [python-indexerror-list-index-out-of-range, python-valueerror-setting-an-array-element-with-a-sequence, python-keyerror]
---
## What it means

The message reads: along axis 0 (rows/the first dimension) the array has **size 0**, so not even index 0 exists. The indexing itself is fine; the array is empty.

Variants say the same thing with other numbers: `index 3 is out of bounds for axis 0 with size 3` (off by one) or `index 0 is out of bounds for axis 1 with size 0` (no columns).

Print the shape right before the failing line:

```python
print(arr.shape, arr.dtype)
```

## Cause 1: `np.where` found nothing

`np.where(cond)` returns a tuple of index arrays. With no matches they are empty, and `[0][0]` fails:

```python
idx = np.where(names == "bob")[0]
if idx.size == 0:
    raise ValueError("bob not found")      # or handle it
first = idx[0]
```

To get the first match or a default, `np.flatnonzero(cond)` returns a flat index array you can check the same way.

## Cause 2: a boolean filter removed every row

```python
selected = data[data[:, 2] > 100]
selected[0]            # IndexError if no row has column 2 > 100
```

Check the condition and the data (wrong column index, values are strings, NaN everywhere, wrong units). Guard the access:

```python
if selected.size:
    print(selected[0])
```

## Cause 3: pandas lookups with `.values[0]`

A very common pattern:

```python
price = df[df["sku"] == sku]["price"].values[0]
```

If `sku` isn't in the frame (typo, whitespace, different type like `"42"` vs `42`), the filter is empty and `.values[0]` raises this error. Handle the miss:

```python
match = df.loc[df["sku"] == sku, "price"]
if match.empty:
    price = None
else:
    price = match.iloc[0]
```

(`.iloc[0]` on an empty Series raises `IndexError: single positional indexer is out-of-bounds`, the pandas version of the same problem.)

Check for type and whitespace issues:

```python
df["sku"] = df["sku"].astype(str).str.strip()
```

## Cause 4: data failed to load

Empty input files, a wrong path to a glob, or a failed image read all produce empty arrays:

```python
files = sorted(glob.glob("data/*.csv"))
print(len(files))      # 0 -> wrong path or working directory

arr = np.loadtxt("data.txt", ndmin=1)
print(arr.shape)
```

`cv2.imread` returns `None` (not an empty array) on failure, which gives a different error; still check it before indexing.

## Cause 5: off-by-one in a loop

```python
for i in range(len(arr) + 1):   # last i is out of bounds
    arr[i]
```

Iterate directly (`for x in arr:`) or use `range(len(arr))`. With `arr[i + 1]` inside the loop, stop at `len(arr) - 1`.

## Cause 6: pre-allocated with the wrong shape

```python
out = np.empty((0, 3))    # zero rows
out[0] = [1, 2, 3]        # IndexError
```

Allocate the right number of rows (`np.empty((n, 3))`), or collect rows in a list and call `np.array(rows)` at the end.
