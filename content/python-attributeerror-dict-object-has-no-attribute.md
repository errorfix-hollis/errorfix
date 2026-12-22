---
error: "AttributeError: 'dict' object has no attribute"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 4, in <module>
      print(user.name)
  AttributeError: 'dict' object has no attribute 'name'
cat: python
description: "You used dot syntax (or a method that doesn't exist) on a Python dict. Here is how to read keys correctly and fix the common cases: .name, .append, .has_key and .iteritems."
tldr: "Dicts are read with brackets, not dots: `user[\"name\"]` or `user.get(\"name\")`. Use `d[key] = value` instead of `.append`, `key in d` instead of `.has_key()`, and `.items()` instead of `.iteritems()`. If you want attribute access, convert to a dataclass or `types.SimpleNamespace(**d)`."
keywords: python attributeerror dict object has no attribute name append has_key iteritems json dot notation key access simplenamespace
related: [python-keyerror, python-attributeerror-dict-object-has-no-attribute-iteritems, python-attributeerror-nonetype-object-has-no-attribute]
---
## What it means

Python dictionaries store **keys**, not **attributes**. `obj.something` looks up an attribute, so `user.name` fails on a dict even if `"name"` is a key. The same error appears when you call a method that dicts don't have, such as `.append()` or the Python 2 methods `.has_key()` and `.iteritems()`.

The text after `attribute` tells you which name was looked up:

```
AttributeError: 'dict' object has no attribute 'name'      # dot access to a key
AttributeError: 'dict' object has no attribute 'append'    # list method on a dict
AttributeError: 'dict' object has no attribute 'has_key'   # removed in Python 3
```

## Cause 1: dot access to a key (very common with JSON)

`json.loads()`, `response.json()` and most config loaders return plain dicts:

```python
data = response.json()
print(data.name)          # AttributeError
```

### Fix 1

```python
print(data["name"])           # KeyError if missing
print(data.get("name"))       # None if missing
print(data.get("name", ""))   # default value
```

Nested data works the same way: `data["user"]["address"]["city"]`.

## Cause 2: you expected an object but got a dict

Code written for a class instance or ORM model gets a dict instead (for example `.to_dict()` output, a cached value or a mocked response).

### Fix 2

Decide on one type. If you really want attribute access, convert:

```python
from types import SimpleNamespace
user = SimpleNamespace(**data)
print(user.name)
```

For a fixed shape, a dataclass gives you type hints too:

```python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    email: str

user = User(**data)       # TypeError if keys don't match the fields
```

`SimpleNamespace(**d)` only converts the top level; nested dicts stay dicts.

## Cause 3: list methods on a dict

```python
counts = {}
counts.append("a")        # AttributeError: 'dict' object has no attribute 'append'
```

### Fix 3

Assign a key, or use a list if you need ordered items:

```python
counts["a"] = 1
counts.update({"b": 2, "c": 3})

# list of values per key
from collections import defaultdict
groups = defaultdict(list)
groups["a"].append(1)
```

## Cause 4: Python 2 dict methods

`has_key`, `iteritems`, `itervalues` and `iterkeys` were removed in Python 3.

### Fix 4

| Python 2 | Python 3 |
|---|---|
| `d.has_key(k)` | `k in d` |
| `d.iteritems()` | `d.items()` |
| `d.itervalues()` | `d.values()` |
| `d.iterkeys()` | `d.keys()` or just `d` |

If the call is inside a third-party package, upgrade that package; old versions often still use these methods.

## Debugging tip

When you are not sure what you got back, print the type and the keys:

```python
print(type(data), list(data.keys()) if isinstance(data, dict) else data)
```

Pasting the JSON into the [JSON formatter](/tools/json-formatter/) shows the exact structure and key names.
