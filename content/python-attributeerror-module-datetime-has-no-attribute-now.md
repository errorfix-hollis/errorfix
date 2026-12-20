---
error: "AttributeError: module 'datetime' has no attribute 'now'"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 3, in <module>
      print(datetime.now())
  AttributeError: module 'datetime' has no attribute 'now'
cat: python
description: "`datetime` is both a module and a class inside that module. After `import datetime`, the name refers to the module, and `now()` lives on the class: `datetime.datetime.now()`."
tldr: "Either call `datetime.datetime.now()` after `import datetime`, or change the import to `from datetime import datetime` and call `datetime.now()`. Also make sure you don't have a file named `datetime.py` in your project."
keywords: python attributeerror module datetime has no attribute now strptime today utcnow from datetime import datetime type object datetime.datetime has no attribute datetime
related: [python-attributeerror-module-has-no-attribute, python-typeerror-cant-compare-offset-naive-and-offset-aware-datetimes, python-typeerror-module-object-is-not-callable]
---
## What it means

The standard library module `datetime` contains classes named `datetime`, `date`, `time`, `timedelta` and `timezone`. Methods like `now()`, `strptime()`, `fromisoformat()` and `utcnow()` belong to the **class** `datetime.datetime`, not to the module.

```python
import datetime
datetime.now()            # AttributeError: module 'datetime' has no attribute 'now'
datetime.datetime.now()   # works
```

The same mistake gives `module 'datetime' has no attribute 'strptime'` or `'fromisoformat'`.

## Fix 1: use the full name

Keep `import datetime` and qualify everything:

```python
import datetime

now = datetime.datetime.now()
today = datetime.date.today()
tomorrow = now + datetime.timedelta(days=1)
parsed = datetime.datetime.strptime("2026-12-20", "%Y-%m-%d")
```

## Fix 2: import the class

```python
from datetime import datetime, date, timedelta, timezone

now = datetime.now()
utc_now = datetime.now(timezone.utc)
parsed = datetime.strptime("2026-12-20", "%Y-%m-%d")
```

Pick one style per file. Mixing them is how this error usually appears: one line does `import datetime`, another (often added later, or in a different import block) does `from datetime import datetime`, and whichever runs last wins.

## The reverse error

If the class was imported and code uses the module style, you get:

```
AttributeError: type object 'datetime.datetime' has no attribute 'datetime'
```

```python
from datetime import datetime
datetime.datetime.now()   # error: datetime is already the class
datetime.now()            # works
```

Similarly `type object 'datetime.datetime' has no attribute 'timedelta'` means you need `from datetime import timedelta` (or `import datetime as dt` and `dt.timedelta`).

A clean way to avoid the ambiguity entirely:

```python
import datetime as dt

dt.datetime.now()
dt.date.today()
dt.timedelta(hours=2)
```

## Cause 3: a local file named `datetime.py`

If you have `datetime.py` (or a `datetime/` folder) in your project, `import datetime` imports **your** file instead of the standard library, and none of the expected names exist. Check what was imported:

```python
import datetime
print(datetime.__file__)
```

If it points into your project, rename the file and delete any stale `__pycache__` folder next to it.

## Cause 4: a variable shadows the name

```python
from datetime import datetime
datetime = "2026-12-20"     # now 'datetime' is a str
datetime.now()              # AttributeError: 'str' object has no attribute 'now'
```

Use a different variable name, such as `created_at`.
