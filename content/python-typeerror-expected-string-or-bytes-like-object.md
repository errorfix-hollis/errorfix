---
error: "TypeError: expected string or bytes-like object"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 7, in <module>
      if re.search(r"\d+", value):
  TypeError: expected string or bytes-like object, got 'float'
cat: python
description: "A function from the re module (or something built on it) was given a value that is not str or bytes, such as None, an int, a list or a pandas NaN float."
tldr: "Convert the value before matching: `re.search(pattern, str(value))`, or skip it with `if isinstance(value, str)`. In pandas use the vectorised string methods with NaN handling: `df[\"col\"].astype(str).str.contains(r\"\\d+\")` or `df[\"col\"].str.contains(r\"\\d+\", na=False)`."
keywords: python typeerror expected string or bytes-like object got float nonetype int list re.search re.sub re.match re.findall pandas nan apply
related: [python-typeerror-expected-str-bytes-or-os-pathlike-object-not-nonetype, python-typeerror-a-bytes-like-object-is-required-not-str, python-attributeerror-nonetype-object-has-no-attribute]
---
## What it means

`re.search`, `re.match`, `re.sub`, `re.findall`, `re.split` and compiled pattern methods only accept `str` or `bytes` as the text to search. Pass anything else and you get this error. Newer Python versions add the actual type at the end (`got 'float'`, `got 'NoneType'`, `got 'list'`), which tells you exactly what arrived.

```python
import re
re.search(r"\d+", 42)        # TypeError ... got 'int'
re.search(r"\d+", None)      # TypeError ... got 'NoneType'
re.search(r"\d+", ["a1"])    # TypeError ... got 'list'
```

## Cause 1: NaN values in a pandas column

The most common case. Missing values in a text column are `float('nan')`, so a regex in `apply` crashes on the first empty cell:

```python
df["digits"] = df["phone"].apply(lambda s: re.sub(r"\D", "", s))   # fails on NaN
```

Fix 1: use pandas string methods, which handle NaN for you:

```python
df["digits"] = df["phone"].str.replace(r"\D", "", regex=True)
mask = df["email"].str.contains(r"@example\.com$", na=False)
```

Or fill/convert first:

```python
df["phone"] = df["phone"].fillna("").astype(str)
```

Note that `astype(str)` turns NaN into the string `"nan"`, so `fillna("")` first if that matters.

## Cause 2: a number instead of a string

IDs, ZIP codes or years read from JSON, CSV or a database often come back as `int`:

```python
re.match(r"^\d{5}$", row["zip"])        # row["zip"] is 12345
re.match(r"^\d{5}$", str(row["zip"]))   # works
```

## Cause 3: None from a failed lookup

`dict.get()`, `os.environ.get()`, a regex group that didn't match, or a function without a `return` can all give `None`:

```python
text = data.get("description")
if text is not None and re.search(r"urgent", text, re.I):
    ...
```

Fix the source if the value should never be missing, rather than hiding it with `str(None)` (which becomes `"None"`).

## Cause 4: passing a list or a whole file object

`re.findall(pattern, lines)` with a list from `readlines()`, or with the file object itself, fails. Join or loop:

```python
with open("log.txt", encoding="utf-8") as f:
    text = f.read()                     # one string
matches = re.findall(r"ERROR: (.*)", text)

# or line by line
for line in lines:
    m = re.search(r"ERROR: (.*)", line)
```

## Cause 5: response object instead of its text

With `requests`, search `r.text` (str) or `r.content` (bytes), not `r` itself:

```python
r = requests.get(url)
re.findall(r'href="([^"]+)"', r.text)
```

## Debugging tip

Print the type right before the failing line: `print(type(value), repr(value))`. In pandas, find the offending rows with `df[~df["col"].map(lambda v: isinstance(v, str))]`. To test the pattern itself, try it in the [regex tester](/tools/regex-tester/).
