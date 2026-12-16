---
error: "AttributeError: module 'collections' has no attribute 'MutableMapping'"
error_full: |
  AttributeError: module 'collections' has no attribute 'MutableMapping'
  AttributeError: module 'collections' has no attribute 'Mapping'
  AttributeError: module 'collections' has no attribute 'Callable'
  ImportError: cannot import name 'Iterable' from 'collections'
cat: python
description: "Python 3.10 removed the old aliases for the abstract base classes in `collections` (`Mapping`, `MutableMapping`, `Callable`, `Iterable`, ...). They now live only in `collections.abc`, so code or packages written for older Python break."
tldr: "In your code, import from `collections.abc`: `from collections.abc import MutableMapping`. If the traceback points into a third-party package, upgrade it (`python -m pip install -U <package>`); old versions of many libraries still use `collections.MutableMapping`."
keywords: python attributeerror module collections has no attribute mutablemapping mapping callable iterable collections.abc python 3.10 cannot import name from collections
related: [python-attributeerror-module-has-no-attribute, python-importerror-cannot-import-name]
---
## What it means

The abstract base classes (`Mapping`, `MutableMapping`, `Sequence`, `Iterable`, `Callable`, `Set`, ...) moved to `collections.abc` back in Python 3.3. For years `collections.Mapping` kept working as a deprecated alias with a `DeprecationWarning`. **Python 3.10 removed those aliases.** Any code that still writes `collections.MutableMapping` now fails.

Check which file triggers it: the last frame of the traceback is either your code or a package in `site-packages`.

## Fix 1: update your own code

```python
# Before (breaks on 3.10+)
import collections
class Config(collections.MutableMapping):
    ...

from collections import Iterable

# After
import collections.abc
class Config(collections.abc.MutableMapping):
    ...

from collections.abc import Iterable
```

Note: the concrete containers are still in `collections` — `OrderedDict`, `defaultdict`, `Counter`, `deque`, `namedtuple`, `ChainMap` did not move. Only the ABCs did.

If you must support very old Python 3 too, `collections.abc` exists in every Python 3.3+, so the new import works everywhere you care about.

## Fix 2: upgrade the package that uses the old import

When the traceback is inside a library, upgrading usually fixes it, because most maintained projects fixed this when 3.10 came out:

```bash
python -m pip install -U <package>
python -m pip show <package>
```

Find the package name from the path in the traceback, e.g. `.../site-packages/pyreadline/...` → `pyreadline`. Some packages were never fixed; the usual move is to switch to the maintained fork or replacement (for example `pyreadline3` instead of `pyreadline` on Windows).

If a pinned version in `requirements.txt` holds you back, relax the pin, or check the project's changelog for the first release supporting Python 3.10.

## Fix 3: run an older Python (temporary)

If you can't change or upgrade the code right now, run it in a Python 3.9 environment:

```bash
# e.g. with pyenv or uv
uv venv --python 3.9 .venv39
```

This only buys time; 3.9 is end-of-life.

## Last resort: a compatibility shim

For a script you can't otherwise fix, you can restore the alias *before* the offending import. This is a hack — prefer fixing or replacing the library:

```python
import collections, collections.abc
for name in ("Mapping", "MutableMapping", "Sequence", "Iterable", "Callable"):
    if not hasattr(collections, name):
        setattr(collections, name, getattr(collections.abc, name))

import old_library  # now imports cleanly
```
