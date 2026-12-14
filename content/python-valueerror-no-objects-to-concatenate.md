---
error: "ValueError: No objects to concatenate"
error_full: |
  Traceback (most recent call last):
    File "merge.py", line 9, in <module>
      df = pd.concat(frames, ignore_index=True)
  ValueError: No objects to concatenate
cat: python
description: "pandas.concat() was called with an empty list (or only None values). Usually the loop that should collect DataFrames found no files or no data."
tldr: "Check that the list you pass to `pd.concat()` is not empty: print `len(frames)`. Fix the glob pattern or path (use an absolute path), and guard with `df = pd.concat(frames) if frames else pd.DataFrame()`."
keywords: pandas no objects to concatenate pd.concat empty list glob read_csv frames none valueerror
related: [python-attributeerror-dataframe-object-has-no-attribute-append, python-filenotfounderror-no-such-file-or-directory, python-keyerror]
---
## What it means

`pd.concat()` needs at least one DataFrame or Series. If the sequence you give it is empty, or contains only `None` (which pandas drops), there is nothing to join and it raises `ValueError: No objects to concatenate`.

```python
import pandas as pd
pd.concat([])            # ValueError: No objects to concatenate
pd.concat([None, None])  # same
```

So the real question is: why is your list empty?

## Cause 1: the glob pattern matched no files

The most common case: reading many CSVs from a folder.

```python
import glob
files = glob.glob("data/*.csv")
frames = [pd.read_csv(f) for f in files]
df = pd.concat(frames)        # fails if files == []
```

`glob` silently returns `[]` when nothing matches. Check:

```python
print(len(files), files[:5])
import os; print(os.getcwd())
```

Fixes:

- Relative paths are resolved from the **current working directory**, not the script folder. Build an absolute path:

  ```python
  from pathlib import Path
  base = Path(__file__).resolve().parent
  files = sorted(base.glob("data/*.csv"))
  ```

- Check the extension and case: `*.csv` does not match `report.CSV` on Linux.
- For subfolders use `glob.glob("data/**/*.csv", recursive=True)` or `Path.rglob("*.csv")`.

## Cause 2: the loop filtered everything out

```python
frames = []
for f in files:
    tmp = pd.read_csv(f)
    if tmp["year"].eq(2024).any():
        frames.append(tmp)
```

If no file passes the condition, `frames` stays empty. Print inside the loop or count matches.

## Cause 3: the function returns None

If you build the list from a helper that forgets to `return`, every element is `None`:

```python
def load(path):
    df = pd.read_csv(path)
    df["src"] = path        # no return!

frames = [load(f) for f in files]   # [None, None, ...]
```

Add `return df`.

## Cause 4: an API or query returned no data

When frames come from paginated API calls or database chunks, an empty result produces an empty list. Handle it explicitly.

## Guard against the empty case

If "no data" is a valid outcome, don't crash:

```python
df = pd.concat(frames, ignore_index=True) if frames else pd.DataFrame(columns=["id", "value"])
```

Or fail with a clear message:

```python
if not files:
    raise FileNotFoundError(f"No CSV files found in {base / 'data'}")
```

Note: `DataFrame.append()` was removed in pandas 2.0, so collecting frames in a list and calling `pd.concat` once is the recommended pattern. It is also much faster than concatenating inside the loop.
