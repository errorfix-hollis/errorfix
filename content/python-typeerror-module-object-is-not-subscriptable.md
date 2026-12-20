---
error: "TypeError: 'module' object is not subscriptable"
error_full: |
  Traceback (most recent call last):
    File "main.py", line 4, in <module>
      print(config["database"])
  TypeError: 'module' object is not subscriptable
cat: python
description: "You used square brackets on a module, e.g. `config[\"key\"]` after `import config`. A module is a namespace, not a dict or list; you need one of the objects inside it."
tldr: "Index the object inside the module, not the module: `config.settings[\"database\"]`, or import it directly with `from config import settings`. Check for a file whose name matches a variable you meant to use (e.g. `data.py` vs a `data` list)."
keywords: python typeerror module object is not subscriptable import config dict square brackets from import name collision typing
related: [python-typeerror-module-object-is-not-callable, python-attributeerror-module-has-no-attribute, python-typeerror-type-object-is-not-subscriptable]
---
## What it means

`x[...]` calls `x.__getitem__`. Modules don't have that, so Python raises this error when the name before the brackets refers to a module object. Print it to confirm:

```python
print(type(config), config)
# <class 'module'> <module 'config' from '/app/config.py'>
```

## Cause 1: indexing the module instead of the dict inside it

```python
# config.py
settings = {"database": "postgres://...", "debug": True}
```

```python
# main.py
import config
config["database"]            # TypeError
config.settings["database"]   # works
```

Or import the object itself:

```python
from config import settings
settings["database"]
```

## Cause 2: a module name collides with a variable

You meant to index a list or dict called `data`, but `data` at that point is a module:

```python
import data            # data.py in your project
...
data[0]                # TypeError
```

This also happens when a later `import` silently replaces a variable with the same name. Rename the variable or the file so they can't clash, or import with an alias: `import data as data_module`.

## Cause 3: importing a package instead of the thing you wanted

Some packages share a name with their main object. For example, with `import json` you can't do `json["key"]`; you need `json.loads(text)["key"]`. The same applies to a module returned from `importlib.import_module(...)`: subscript the attribute, not the module.

```python
import json
data = json.loads('{"key": 1}')
data["key"]
```

## Cause 4: type hints on old Python

`typing` generics need the class, not the module:

```python
import typing
def f(x: typing[int]): ...          # TypeError: 'module' object is not subscriptable

from typing import List
def f(x: List[int]): ...            # works
def f(x: list[int]): ...            # works on Python 3.9+
```

## Quick debugging

```python
import inspect
print(inspect.ismodule(config))
print(dir(config))      # see which names the module actually provides
```

Find the name you need in `dir()` output and subscript that.
