---
error: "TypeError: 'str' object cannot be interpreted as an integer"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 2, in <module>
      for i in range(n):
               ^^^^^^^^
  TypeError: 'str' object cannot be interpreted as an integer
cat: python
description: "A function that needs an integer, most often range(), got a string. Usually the value came from input(), sys.argv, a file, an environment variable or JSON and was never converted with int()."
tldr: "Convert the value before using it: `n = int(input(\"How many? \"))` then `range(n)`. For argparse use `parser.add_argument(\"--count\", type=int)`; for env vars `int(os.environ.get(\"WORKERS\", \"4\"))`."
keywords: python typeerror str object cannot be interpreted as an integer range input int conversion sys.argv argparse type=int os.environ list insert pop
related: [python-typeerror-float-object-cannot-be-interpreted-as-an-integer, python-valueerror-invalid-literal-for-int-with-base-10, python-typeerror-can-only-concatenate-str-not-int-to-str]
---
## What it means

Some built-ins only accept real integers (objects that implement `__index__`): `range()`, `list.insert()`, `list.pop()` and others. Python does not convert `"5"` to `5` automatically, so passing a string raises this `TypeError`.

```python
n = "5"
range(n)          # TypeError: 'str' object cannot be interpreted as an integer
range(int(n))     # OK
```

Print the type to confirm: `print(type(n), repr(n))`.

## Cause 1: input() always returns a string

```python
n = input("How many? ")       # "3", a str
for i in range(n):            # TypeError
    ...
```

Fix: convert, and handle bad input:

```python
try:
    n = int(input("How many? "))
except ValueError:
    print("Please enter a whole number")
    raise SystemExit(1)

for i in range(n):
    ...
```

If the user can type something like `3.5`, `int()` raises `ValueError: invalid literal for int() with base 10`; use `int(float(s))` only if rounding down is really what you want.

## Cause 2: command-line arguments

Everything in `sys.argv` is a string:

```python
import sys
count = int(sys.argv[1])
```

With `argparse`, declare the type so conversion and error messages are handled for you:

```python
import argparse
parser = argparse.ArgumentParser()
parser.add_argument("--count", type=int, default=10)
args = parser.parse_args()
for i in range(args.count):
    ...
```

## Cause 3: environment variables and config files

`os.environ` values, `.env` files, INI files (`configparser`) and CSV cells are all strings:

```python
import os
workers = int(os.environ.get("WORKERS", "4"))
```

For `configparser`, use the typed getter: `config.getint("server", "port")`.

## Cause 4: JSON or API data with quoted numbers

An API might return `{"limit": "20"}` instead of `{"limit": 20}`. Convert at the boundary where the data enters your program:

```python
limit = int(data["limit"])
```

With pydantic or dataclasses-style validation, declaring the field as `int` does this conversion for you.

## Cause 5: list methods with a string index

```python
items = ["a", "b", "c"]
idx = "1"
items.pop(idx)          # TypeError: 'str' object cannot be interpreted as an integer
items.insert(idx, "x")  # same error
items.pop(int(idx))     # OK
```

## Cause 6: a variable was overwritten with a string

If the value was an int earlier, look for a later assignment that reused the name, e.g. `size = f"{size}px"` or `n = line.strip()` inside a loop. Use a separate name for the formatted value.

## Related errors

- If the value is a float (e.g. `len(x) / 2`), you get the [float version of this error](/python/python-typeerror-float-object-cannot-be-interpreted-as-an-integer/); use `//` for integer division.
- If `int()` itself fails on the string, see [invalid literal for int() with base 10](/python/python-valueerror-invalid-literal-for-int-with-base-10/).
