---
error: "ValueError: cannot convert float NaN to integer"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 7, in <module>
      age = int(row["age"])
  ValueError: cannot convert float NaN to integer
cat: python
description: "`int()` (or a cast to an integer dtype) got a NaN value. NaN is a float that has no integer equivalent; it usually comes from missing values in pandas/NumPy data or from a calculation like 0/0."
tldr: "Handle missing values before converting: `df[\"age\"] = df[\"age\"].fillna(0).astype(int)`, drop them with `df.dropna(subset=[\"age\"])`, or use pandas' nullable integer type: `df[\"age\"].astype(\"Int64\")`. For single values, check `math.isnan(x)` first."
keywords: python valueerror cannot convert float nan to integer int nan pandas astype int fillna dropna Int64 nullable integer intcastingnanerror non-finite values na or inf numpy isnan
related: [python-valueerror-input-contains-nan, python-valueerror-could-not-convert-string-to-float, python-overflowerror-python-int-too-large-to-convert-to-c-long]
---
## What it means

NaN ("not a number") is a special float value. Python can't convert it to an integer, so `int(float("nan"))` raises this error. The same happens with `round(nan)` and `math.floor(nan)`. Infinity gives a different error: `OverflowError: cannot convert float infinity to integer`.

In pandas, `df["col"].astype(int)` on a column with missing values raises a similar error (`IntCastingNaNError: Cannot convert non-finite values (NA or inf) to integer` in recent versions).

## Cause 1: missing values in a pandas column

pandas stores missing numbers as NaN, which also turns integer columns into `float64`:

```python
import pandas as pd
df = pd.DataFrame({"age": [31, None, 45]})
df["age"].dtype          # float64
df["age"].astype(int)    # error
```

Find them:

```python
df["age"].isna().sum()
df[df["age"].isna()]
```

**Fix A: fill them**

```python
df["age"] = df["age"].fillna(0).astype(int)
```

**Fix B: drop the rows**

```python
df = df.dropna(subset=["age"])
df["age"] = df["age"].astype(int)
```

**Fix C: keep them as missing with a nullable integer dtype** (capital I):

```python
df["age"] = df["age"].astype("Int64")   # 31, <NA>, 45
```

When reading CSVs, you can request it directly: `pd.read_csv("people.csv", dtype={"age": "Int64"})`.

## Cause 2: converting single values in a loop

```python
for _, row in df.iterrows():
    age = int(row["age"])   # NaN row -> ValueError
```

**Fix:** check first:

```python
import math

value = row["age"]
age = int(value) if not pd.isna(value) else None
# plain floats: math.isnan(value)
```

`pd.isna` also handles `None` and `pd.NA`; `math.isnan` only accepts numbers.

## Cause 3: NaN produced by a calculation

`0/0` with NumPy, the mean of an empty array, `np.log(-1)` or `np.sqrt(-1)` produce NaN (with a `RuntimeWarning`), which then fails at `int()`:

```python
import numpy as np
avg = np.mean([])     # nan, RuntimeWarning: Mean of empty slice
int(avg)              # ValueError
```

**Fix:** guard the input (`if len(values):`) or check the result with `np.isnan` before converting.

## Cause 4: NumPy integer arrays

`np.array([1.0, np.nan]).astype(int)` doesn't raise; it silently produces a large meaningless integer for the NaN element (and may emit a `RuntimeWarning`). Indexing with such values then fails later in confusing ways. Replace NaNs first:

```python
arr = np.nan_to_num(arr, nan=0).astype(int)
```

## Cause 5: plotting and image sizes

Errors from Matplotlib, PIL or OpenCV with this message usually mean a computed size or coordinate is NaN, for example a scale factor from an empty dataset. Print the values passed in and trace back where the NaN came from.
