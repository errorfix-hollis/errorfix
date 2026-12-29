---
error: "OverflowError: Python int too large to convert to C long"
error_full: |
  Traceback (most recent call last):
    File "read.py", line 3, in <module>
      csv.field_size_limit(sys.maxsize)
  OverflowError: Python int too large to convert to C long
cat: python
description: "A Python integer was passed to C code (the csv module, NumPy, pandas, ctypes) that stores it in a fixed-size C integer, and the value doesn't fit. On Windows a C long is only 32 bits, so this appears there much more often."
tldr: "For `csv.field_size_limit(sys.maxsize)` on Windows use `csv.field_size_limit(2**31 - 1)`. For NumPy/pandas, use a wider dtype (`dtype=np.int64`, `np.uint64`), `float`, or `dtype=object` for arbitrarily large ints; read big ID columns as strings (`dtype={\"id\": str}`)."
keywords: python overflowerror python int too large to convert to c long csv field_size_limit sys.maxsize windows numpy int32 int64 pandas dtype object big integer
related: [python-valueerror-invalid-literal-for-int-with-base-10, python-typeerror-float-object-cannot-be-interpreted-as-an-integer, python-valueerror-could-not-convert-string-to-float]
---
## What it means

Python's `int` has no size limit, but C integers do. When a library hands your number to C code that expects a `long`, the value must fit:

- 64-bit Linux and macOS: C `long` is 64 bits (max `9223372036854775807`)
- Windows (even 64-bit): C `long` is 32 bits (max `2147483647`)

So code that works on Linux can raise this on Windows with the same values.

## Cause 1: csv.field_size_limit(sys.maxsize) on Windows

A popular snippet for "field larger than field limit" errors:

```python
import csv, sys
csv.field_size_limit(sys.maxsize)   # OverflowError on Windows
```

`sys.maxsize` is 2**63 - 1 on 64-bit Windows, which doesn't fit a 32-bit long. Use the 32-bit maximum, which is plenty for any real field:

```python
csv.field_size_limit(2**31 - 1)
```

Or, portable:

```python
max_int = sys.maxsize
while True:
    try:
        csv.field_size_limit(max_int)
        break
    except OverflowError:
        max_int //= 10
```

## Cause 2: NumPy array with a value outside its dtype

```python
import numpy as np
np.array([2**63], dtype=np.int64)   # OverflowError
```

NumPy integer dtypes are fixed-size. Pick one that fits:

```python
np.array([2**63], dtype=np.uint64)   # unsigned, up to 2**64 - 1
np.array([2**70], dtype=float)       # approximate
np.array([2**70], dtype=object)      # exact Python ints, slower
```

For smaller dtypes NumPy 2 words it differently, e.g. `Python integer 300 out of bounds for int8`, but the cause is the same.

On Windows with NumPy 1.x, the default integer type is 32-bit, so `np.array([3_000_000_000], dtype=int)` overflows there but not on Linux. Specify `dtype=np.int64` explicitly, or upgrade to NumPy 2, where the default integer is 64-bit on Windows too.

## Cause 3: pandas columns with huge IDs

Very large numeric identifiers (some Twitter/Discord IDs, hashes, account numbers) can overflow when pandas converts them, for example in `astype(int)` or when building an `Int64` column. IDs aren't for arithmetic, so read them as strings:

```python
df = pd.read_csv("data.csv", dtype={"id": str})
```

## Cause 4: ctypes, struct and C extensions

C extensions that expect a `long` raise the same error. The standard library behaves differently: `struct.pack("l", ...)` raises `struct.error`, and `ctypes.c_long(...)` silently cuts the value off. Use a wider type (`c_longlong`, `c_uint64`, format `"q"`/`"Q"`) that matches what the C side expects.

## Cause 5: timestamps and sizes from bad data

Values like `datetime.fromtimestamp(1e20)` or `range()`/`seek()` with a corrupt huge number can also hit C limits (sometimes with a slightly different message). Validate the input: often the "number" is milliseconds treated as seconds, or a parse error. To check a timestamp quickly, use the [Unix timestamp converter](/tools/unix-timestamp-converter/).
