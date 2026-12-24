---
error: "TypeError: 'NoneType' object does not support item assignment"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 12, in <module>
      config["debug"] = True
  TypeError: 'NoneType' object does not support item assignment
cat: python
description: "You wrote `x[key] = value` but `x` is `None`, not a dict, list or DataFrame. Usually a method that works in place returned None, or a function forgot to return. Here is how to find which one and fix it."
tldr: "The variable on the left of `[...] =` is None. Don't reassign the result of in-place methods (`d = d.update(...)`, `df = df.drop(..., inplace=True)`, `lst = lst.sort()`); make sure your function ends with `return obj`; initialise with `{}`/`[]` instead of `None`. Check with `print(type(x))` just before the line."
keywords: python typeerror nonetype object does not support item assignment none dict list inplace=True pandas update sort return None function missing return
related: [python-typeerror-nonetype-object-is-not-subscriptable, python-attributeerror-nonetype-object-has-no-attribute, python-typeerror-str-object-does-not-support-item-assignment]
---
## What it means

`obj[key] = value` calls `obj.__setitem__`. `None` has no such method, so Python raises this error. The bug is not on this line: it is wherever the variable *became* `None`. Print it just before the failing line:

```python
print(type(config), config)
```

Then look for one of the causes below.

## Cause 1: you saved the return value of an in-place method

Many methods change the object and return `None`:

```python
settings = {}
settings = settings.update({"a": 1})   # update() returns None
settings["b"] = 2                       # TypeError

items = [3, 1, 2]
items = items.sort()                    # sort() returns None
```

**Fix:** call the method without reassigning.

```python
settings.update({"a": 1})
settings["b"] = 2

items.sort()          # or: items = sorted(items)
```

The same applies to `list.append`, `list.extend`, `list.reverse`, `dict.clear`, `random.shuffle`.

## Cause 2: pandas with `inplace=True`

```python
df = df.drop(columns=["tmp"], inplace=True)   # df is now None
df["total"] = df["a"] + df["b"]                # TypeError
```

**Fix:** use one style, not both:

```python
df = df.drop(columns=["tmp"])        # preferred
# or
df.drop(columns=["tmp"], inplace=True)
```

Same for `set_index`, `reset_index`, `fillna`, `rename`, `sort_values`, `dropna`.

## Cause 3: the function has no `return` (or returns on only some paths)

A Python function without a `return` returns `None`:

```python
def load_config(path):
    cfg = json.load(open(path))
    # forgot: return cfg

config = load_config("config.json")
config["debug"] = True    # TypeError
```

**Fix:** return the object, and check every branch:

```python
def load_config(path):
    if not os.path.exists(path):
        return {}
    with open(path) as f:
        return json.load(f)
```

## Cause 4: a lookup that returned None

`dict.get()`, `re.match()`, ORM `.first()` and many APIs return `None` when nothing is found:

```python
user = users.get(user_id)   # None if missing
user["seen"] = True
```

**Fix:** handle the missing case, or give a default:

```python
user = users.setdefault(user_id, {})
user["seen"] = True
```

## Cause 5: variable initialised to None

```python
cache = None
cache["key"] = 1
```

**Fix:** start with an empty container: `cache = {}`. For function defaults use `None` and replace it inside the function:

```python
def add(item, bucket=None):
    if bucket is None:
        bucket = []
    bucket.append(item)
    return bucket
```

## Tip: catch it earlier

Type checkers (mypy, Pyright) flag most of these before you run the code, e.g. `Value of type "None" is not indexable`, if your functions have return type hints.
