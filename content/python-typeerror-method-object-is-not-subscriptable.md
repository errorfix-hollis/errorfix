---
error: "TypeError: 'method' object is not subscriptable"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 12, in <module>
      first = df.head[5]
  TypeError: 'method' object is not subscriptable
cat: python
description: "You used square brackets on a method instead of calling it first, e.g. `obj.items[0]` or `df.head[5]`. Add the missing parentheses and index the result."
tldr: "Call the method before indexing: `df.head(5)` not `df.head[5]`, `list(d.keys())[0]` not `d.keys[0]`, `obj.get_items()[0]` not `obj.get_items[0]`. If an attribute and a method share a name, rename one."
keywords: python typeerror method object is not subscriptable square brackets parentheses pandas groupby head bound method call
related: [python-typeerror-builtin-function-or-method-object-is-not-subscriptable, python-typeerror-type-object-is-not-subscriptable, python-typeerror-nonetype-object-is-not-subscriptable]
---
## What it means

`x[...]` calls `x.__getitem__`. A *bound method* (a function defined in a class, accessed through an instance) has no `__getitem__`, so Python raises this error. In almost every case the code meant to call the method and index what it returns.

For built-in methods (`dict.keys`, `str.split`, `list.append`) the message says `'builtin_function_or_method' object is not subscriptable` instead; the fix is the same.

## Cause 1: missing parentheses

```python
class Cart:
    def items(self):
        return ["apple", "pear"]

cart = Cart()
cart.items[0]      # TypeError: 'method' object is not subscriptable
cart.items()[0]    # 'apple'
```

## Cause 2: pandas methods used like accessors

Many pandas objects mix *accessors* (indexed with `[]`) and *methods* (called with `()`). The ones that take brackets are `df.loc`, `df.iloc`, `df.at`, `df.iat` and `df["col"]`. These are methods:

```python
df.head[5]               # wrong
df.head(5)               # right

df.groupby["city"]       # wrong
df.groupby("city")       # right

df.sort_values["price"]  # wrong
df.sort_values("price")  # right

df.drop["col"]           # wrong
df.drop(columns=["col"]) # right
```

The reverse mistake, `df.loc("a")`, gives `'_LocIndexer' object is not callable`.

## Cause 3: a property became a method (or the other way round)

After a refactor, code that used to read an attribute may now hit a method:

```python
class User:
    def __init__(self, roles):
        self._roles = roles

    def roles(self):           # was @property before
        return self._roles

User(["admin"]).roles[0]       # TypeError: 'method' object is not subscriptable
```

Either restore the decorator so access without parentheses is intended, or update the callers to `user.roles()[0]`:

```python
class User:
    def __init__(self, roles):
        self._roles = roles

    @property
    def roles(self):
        return self._roles

User(["admin"]).roles[0]       # 'admin'
```

## Cause 4: passing a method where data was expected

```python
values = obj.get_values     # forgot ()
process(values)             # crashes inside process() on values[0]
```

The traceback line shows the indexing, but the bug is where the variable was assigned. Print it to check:

```python
print(type(values))   # <class 'method'>
```

## How to find it fast

Look at the expression right before `[` on the failing line. Add a `print(type(that_expression))` or check it in a debugger. If it says `method`, add `()` (with any required arguments) before the bracket.
