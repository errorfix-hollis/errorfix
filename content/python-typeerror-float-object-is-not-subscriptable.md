---
error: "TypeError: 'float' object is not subscriptable"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 4, in <module>
      print(price[0])
            ~~~~~^^^
  TypeError: 'float' object is not subscriptable
cat: python
description: "You used square brackets (`x[0]`, `x['key']`, `x[1:3]`) on a float. Floats are single numbers, not sequences or dicts, so they can't be indexed."
tldr: "Print `type(x)` and `x` right before the failing line to see where the float came from. Usually a variable was overwritten with a number, a function returned a float instead of a list, or a pandas/NaN value slipped in. For digits use `str(x)[0]`; for nested data index the container, not the value."
keywords: python typeerror float object is not subscriptable numpy float64 not subscriptable pandas nan index float square brackets list overwritten variable
related: [python-typeerror-int-object-is-not-subscriptable, python-typeerror-nonetype-object-is-not-subscriptable, python-typeerror-float-object-is-not-iterable]
---
## What it means

"Subscriptable" means an object supports `obj[...]`: lists, tuples, strings, dicts, arrays. A `float` doesn't. Python is telling you that the thing in front of the brackets is a number at that moment, even if you expected a list or dict.

Debug it first:

```python
print(type(price), repr(price))
```

The variant `'numpy.float64' object is not subscriptable` is the same problem with a NumPy scalar.

## Cause 1: the variable was reassigned to a float

```python
prices = [9.99, 4.50, 12.00]
for prices in prices:          # loop variable overwrites the list
    ...
print(prices[0])               # prices is now 12.0 -> TypeError
```

Use a different name for the loop variable:

```python
for p in prices:
    ...
```

Same with `total = total[0] + ...` patterns, or reusing names like `value` for both a row and a cell.

## Cause 2: indexing one level too deep

```python
data = {"temps": [21.5, 23.1]}
t = data["temps"][0]     # 21.5
t[0]                     # TypeError: t is already the float
```

Check the structure (print it, or for JSON paste it into the [JSON formatter](/tools/json-formatter/)) and drop the extra index.

## Cause 3: a function returns a float, not a list

```python
def stats(xs):
    return sum(xs) / len(xs)      # returns one float

avg = stats(nums)[0]              # TypeError
```

Either use the return value directly, or make the function return what you index:

```python
def stats(xs):
    return sum(xs) / len(xs), min(xs), max(xs)   # tuple

mean, lo, hi = stats(nums)
```

## Cause 4: pandas / NumPy values

Iterating over a column gives scalars, and missing values are `NaN`, which is a float:

```python
for row in df["coords"]:
    lat = row[0]          # fails on rows where coords is NaN
```

Skip or fill missing values first:

```python
for row in df["coords"].dropna():
    lat = row[0]
```

Also `df.loc[i, "price"]` already returns the cell value; don't index it again.

## Cause 5: you want a digit or part of a number

To get characters of a number, convert it to a string:

```python
x = 3.14159
str(x)[0]          # '3'
f"{x:.2f}"         # '3.14'  (for rounding, use round(x, 2))
int(x)             # 3
```

## Cause 6: indexing the result of a numeric call

`round(price)[1]` or `math.floor(n)[0]` index the numeric result of the call. Remove the brackets or move them to where the list actually is.
