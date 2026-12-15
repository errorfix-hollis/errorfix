---
error: "ValueError: All arrays must be of the same length"
error_full: |
  Traceback (most recent call last):
    File "scrape.py", line 30, in <module>
      df = pd.DataFrame({"name": names, "price": prices})
    ...
  ValueError: All arrays must be of the same length
cat: python
description: "You built a pandas DataFrame from a dict of lists (or arrays) and the lists don't all have the same number of items. pandas needs one value per row in every column."
tldr: "Print the lengths: `{k: len(v) for k, v in data.items()}`. Fix the code that produced the short list (often a scraper skipping missing fields), or pad the gaps with NaN: `pd.DataFrame({k: pd.Series(v) for k, v in data.items()})`."
keywords: pandas valueerror all arrays must be of the same length dataframe dict of lists different lengths pd series pad nan from_dict orient index scraping beautifulsoup
related: [python-valueerror-length-of-values-does-not-match-length-of-index, python-keyerror, python-valueerror-no-objects-to-concatenate]
---
## What it means

`pd.DataFrame(dict_of_lists)` treats each key as a column and each list as that column's values. If one list has 10 items and another has 9, pandas can't line them up into rows, so it raises this error.

Find the mismatch first:

```python
data = {"name": names, "price": prices, "rating": ratings}
print({k: len(v) for k, v in data.items()})
# {'name': 20, 'price': 20, 'rating': 17}
```

## Cause 1: a scraper that skips missing fields

The classic case: you collect each field in a separate list, and some items have no rating, so nothing is appended for them:

```python
for item in soup.select(".product"):
    names.append(item.select_one(".name").text)
    r = item.select_one(".rating")
    if r:
        ratings.append(r.text)       # skipped for some items
```

Even if you padded the lists afterwards, the values would be misaligned (item 5's rating would end up next to item 4). Build **one record per item** instead, with `None` for missing fields:

```python
rows = []
for item in soup.select(".product"):
    r = item.select_one(".rating")
    rows.append({
        "name": item.select_one(".name").text,
        "rating": r.text if r else None,
    })

df = pd.DataFrame(rows)   # list of dicts: missing keys become NaN
```

A list of dicts never has this problem, because each row carries its own values.

## Cause 2: the lists really are different lengths and that's fine

If the columns are independent (e.g. results of different experiments) and you just want them side by side, wrap each list in a `Series`. pandas aligns Series on their index and fills the gaps with `NaN`:

```python
df = pd.DataFrame({k: pd.Series(v) for k, v in data.items()})
```

An equivalent trick:

```python
df = pd.DataFrame.from_dict(data, orient="index").T
```

Note that with `orient="index"` + transpose, mixed column types may become `object` dtype; convert afterwards with `df.astype(...)` or `pd.to_numeric`.

## Cause 3: a scalar or nested value in one column

Mixing lists with arrays of a different shape also triggers it, for example a 2-D NumPy array as one column or a list of lists where you expected a flat list. Check:

```python
import numpy as np
print({k: np.shape(v) for k, v in data.items()})
```

Flatten with `np.ravel(arr)` or pick the column you meant (`arr[:, 0]`).

A plain scalar is fine (it is broadcast to every row) as long as at least one column is a list: `pd.DataFrame({"x": [1, 2, 3], "source": "api"})`.

## Cause 4: off-by-one when building lists in a loop

Appending a header row to one list, or reading a file where one column has a trailing empty line, leaves one list one item longer. Compare the first and last items of each list to spot it, or slice to a common length only if you are sure the extra items are junk:

```python
n = min(len(v) for v in data.values())
df = pd.DataFrame({k: v[:n] for k, v in data.items()})
```
