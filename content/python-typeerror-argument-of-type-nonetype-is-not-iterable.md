---
error: "TypeError: argument of type 'NoneType' is not iterable"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 12, in <module>
      if "admin" in user_roles:
  TypeError: argument of type 'NoneType' is not iterable
cat: python
description: "You used the `in` operator (or `not in`) on a value that is `None`. Python can only check membership in strings, lists, dicts, sets and other containers, so the left side of `in` was fine but the right side was `None`."
tldr: "Find the variable on the right of `in` and see why it is `None` (a function with no `return`, `dict.get()` / `os.environ.get()` on a missing key, a failed `re.search`). Guard it: `if value and \"x\" in value:` or give a default: `\"x\" in (value or \"\")` / `os.environ.get(\"VAR\", \"\")`."
keywords: python typeerror argument of type nonetype is not iterable in operator membership test none dict get os environ get function returns none re search
related: [python-typeerror-nonetype-object-is-not-iterable, python-attributeerror-nonetype-object-has-no-attribute, python-typeerror-nonetype-object-is-not-subscriptable]
---
## What it means

`x in y` calls `y.__contains__(x)` (or iterates over `y`). When `y` is `None`, there is nothing to search, so Python raises this error. The traceback line always contains `in` or `not in`; the value **after** it is `None`.

The same message with another type (`argument of type 'int' is not iterable`) means you tested membership in a number.

Quick check:

```python
print(repr(user_roles), type(user_roles))
```

## Cause 1: a function that returns nothing

A function without a `return` statement (or with a code path that falls off the end) returns `None`:

```python
def get_roles(user):
    if user.is_active:
        return user.roles
    # inactive users -> returns None

if "admin" in get_roles(user):   # TypeError for inactive users
    ...
```

Fix: return an empty container on every path:

```python
def get_roles(user):
    if user.is_active:
        return user.roles
    return []
```

Watch out for in-place methods too: `list.sort()`, `list.append()` and `dict.update()` return `None`, so `items = items.sort()` leaves you with `None`.

## Cause 2: `dict.get()` or `os.environ.get()` on a missing key

```python
tags = post.get("tags")          # None if "tags" is missing
if "python" in tags: ...

if "prod" in os.environ.get("APP_ENV"):   # None if not set
    ...
```

Fix: pass a default:

```python
tags = post.get("tags", [])
if "prod" in os.environ.get("APP_ENV", ""):
    ...
```

Note that a JSON value of `null` still gives `None` even with a default, because the key exists. Use `post.get("tags") or []` to cover both.

## Cause 3: a regex or lookup that found nothing

`re.search()`, `re.match()`, BeautifulSoup's `find()` and many ORM `first()` calls return `None` when there is no match:

```python
m = re.search(r"id=(\d+)", url)
if "1" in m.group(1): ...       # AttributeError if m is None

link = soup.find("a")
if "http" in link.get("href"):  # href attribute missing -> None
    ...
```

Check before using the result:

```python
href = link.get("href") if link else None
if href and "http" in href:
    ...
```

## Fix: guard the membership test

When `None` is a legitimate value, short-circuit it:

```python
if user_roles and "admin" in user_roles:
    ...

# or normalise once
user_roles = user_roles or []
```

`and` stops evaluating as soon as `user_roles` is falsy, so the `in` never runs on `None`.

If `None` should never happen, raise a clear error early instead of hiding it:

```python
if user_roles is None:
    raise ValueError(f"no roles loaded for user {user.id}")
```
