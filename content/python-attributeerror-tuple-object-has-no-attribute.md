---
error: "AttributeError: 'tuple' object has no attribute"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 9, in <module>
      print(row.name)
  AttributeError: 'tuple' object has no attribute 'name'
cat: python
description: "The value is a tuple, not the object you expected. Usually a stray trailing comma, a function that returns several values, or a database row. Here is how to find which one and fix it."
tldr: "Check for a trailing comma (`x = get_user(),` makes a tuple), unpack multi-value returns (`user, err = f()`), index DB rows (`row[0]`) or use a dict/named row factory, and use a list instead of a tuple if you need `.append()`."
keywords: python attributeerror tuple object has no attribute trailing comma return multiple values fetchone row append sqlite3 row_factory namedtuple
related: [python-attributeerror-list-object-has-no-attribute, python-attributeerror-nonetype-object-has-no-attribute, python-typeerror-tuple-object-does-not-support-item-assignment]
---
## What it means

You accessed `.something` on a value that is a `tuple`. Tuples only have `count()` and `index()`. The real question is *why* the value is a tuple. Print it:

```python
print(type(value), repr(value))
```

## Cause 1: trailing comma

A comma, not parentheses, creates a tuple. This is the most common cause and is easy to miss:

```python
self.client = make_client(),     # tuple of one element!
self.client.get("/")             # AttributeError: 'tuple' object has no attribute 'get'
```

Remove the comma:

```python
self.client = make_client()
```

The same happens in `return value,` and in dict-style config written as `TIMEOUT = 30,`.

## Cause 2: the function returns several values

`return a, b` returns one tuple:

```python
def load():
    return user, settings

user = load()
user.email        # AttributeError
```

Unpack it:

```python
user, settings = load()
```

Libraries do this too, e.g. `Model.objects.get_or_create()` in Django returns `(obj, created)`:

```python
obj, created = Tag.objects.get_or_create(name="python")
```

## Cause 3: database rows are tuples

`sqlite3`, `psycopg2` and `mysql.connector` return rows as tuples by default:

```python
row = cur.execute("SELECT id, name FROM users").fetchone()
row.name    # AttributeError
row[1]      # works
```

For name access in `sqlite3`:

```python
conn.row_factory = sqlite3.Row
row = conn.execute("SELECT id, name FROM users").fetchone()
row["name"]
```

In psycopg2, use `cursor_factory=psycopg2.extras.RealDictCursor` (dict) or `NamedTupleCursor` (`row.name`).

## Cause 4: you need a list, not a tuple

```python
items = (1, 2, 3)
items.append(4)    # AttributeError: 'tuple' object has no attribute 'append'
```

Tuples are immutable. Convert: `items = list(items)`, then append.

## Cause 5: iterating pairs

`dict.items()`, `enumerate()` and `zip()` yield tuples:

```python
for entry in users.items():
    entry.email          # entry is (key, value)

for key, user in users.items():
    user.email           # works
```

## Cause 6: NumPy / pandas shape

`arr.shape` and `df.shape` are tuples, so `df.shape.rows` fails. Use `rows, cols = df.shape`.

Fix the place where the tuple was *created*, not just the line in the traceback.
