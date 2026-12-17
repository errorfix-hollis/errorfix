---
error: "KeyError: 'column_name' (pandas)"
error_full: |
  Traceback (most recent call last):
    File "/venv/lib/python3.12/site-packages/pandas/core/indexes/base.py", line 3805, in get_loc
      return self._engine.get_loc(casted_key)
  ...
  KeyError: 'Name'

  The above exception was the direct cause of the following exception:
    File "report.py", line 5, in <module>
      print(df['Name'])
  KeyError: 'Name'
cat: python
description: "The column label you used doesn't exist in the DataFrame exactly as written. Usually hidden whitespace, different capitalization, a BOM, a wrong CSV separator, or the column has become the index."
tldr: "Print `df.columns.tolist()` to see the real labels. Clean them with `df.columns = df.columns.str.strip()`, read CSVs with the right `sep=` and `encoding='utf-8-sig'`, and after `groupby`/`set_index` use `reset_index()` to turn the index back into a column. For optional columns use `df.get('Name')` or `if 'Name' in df.columns`."
keywords: pandas keyerror column name dataframe df.columns strip whitespace case sensitive read_csv sep delimiter encoding utf-8-sig bom set_index groupby reset_index get_loc indexes base.py loc
related: [python-keyerror, python-valueerror-length-of-values-does-not-match-length-of-index, python-pandas-truth-value-of-a-series-is-ambiguous]
---
## What it means

`df['Name']` and `df.loc[:, 'Name']` look up a label in the column index. If no label is *exactly* equal to `'Name'`, pandas raises `KeyError` from `get_loc` in `pandas/core/indexes/base.py`. The traceback is long, but the last line names the label it couldn't find.

The first step is always to look at the real labels, including invisible characters:

```python
print(df.columns.tolist())
# ['Name ', 'age', 'City']   <- note the trailing space
```

## Cause 1: whitespace or capitalization

Labels are case-sensitive and spaces count: `'Name '` ≠ `'Name'` ≠ `'name'`.

```python
df.columns = df.columns.str.strip()          # remove leading/trailing spaces
df.columns = df.columns.str.lower()          # optional: normalize case
df = df.rename(columns={'Customer Name': 'name'})
```

## Cause 2: CSV read with the wrong separator

If the file uses `;` or tabs, `read_csv` puts the whole header line in **one** column, so every lookup fails:

```python
print(df.columns.tolist())
# ['Name;Age;City']
```

```python
df = pd.read_csv('data.csv', sep=';')        # or sep='\t'
df = pd.read_csv('data.csv', sep=None, engine='python')   # let pandas sniff it
```

## Cause 3: byte-order mark in the first header

Files saved by Excel as "CSV UTF-8" start with a BOM. The first column then shows up as `'\ufeffName'`, which prints like `Name` but doesn't match.

```python
df = pd.read_csv('data.csv', encoding='utf-8-sig')
```

## Cause 4: the column became the index

After `set_index('Name')`, `groupby('Name').sum()` or `pivot_table(index='Name')`, `Name` is no longer a column:

```python
summary = df.groupby('Name').sum()
summary['Name']                    # KeyError

summary = df.groupby('Name', as_index=False).sum()   # keep it as a column
# or
summary = summary.reset_index()
```

To read index values directly, use `summary.index`.

## Cause 5: header row isn't the first row

If the file has title lines above the header, the real labels are in the data and the columns are something like `'Unnamed: 1'`. Tell pandas where the header is:

```python
df = pd.read_csv('report.csv', skiprows=2)          # or header=2
df = pd.read_excel('report.xlsx', sheet_name='Data', header=1)
```

With Excel files, also check you're reading the right sheet.

## Cause 6: row label with df[...] or wrong axis

`df['row_label']` looks for a column. For rows use `df.loc['row_label']`. For dropping, `df.drop('Name')` drops a **row** label by default (and raises KeyError if it's a column); use `df.drop(columns='Name')`.

## Handle optional columns safely

```python
if 'Name' in df.columns:
    names = df['Name']

names = df.get('Name')                                 # None if missing
df = df.reindex(columns=['Name', 'Age'])               # missing ones filled with NaN
df.drop(columns=['tmp'], errors='ignore')
```

To inspect a CSV's header and separator before loading it, the [CSV to JSON tool](/tools/csv-to-json/) shows how the columns are split.
