---
error: "TypeError: can't compare offset-naive and offset-aware datetimes"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 12, in <module>
      if expires_at < datetime.now():
  TypeError: can't compare offset-naive and offset-aware datetimes
cat: python
description: "One datetime has a timezone (`tzinfo` set) and the other doesn't. Python refuses to compare or subtract them. Make both aware (recommended) or both naive."
tldr: "Use aware datetimes everywhere: `datetime.now(timezone.utc)` instead of `datetime.now()` / `datetime.utcnow()`. To fix a naive value that you know is UTC: `dt.replace(tzinfo=timezone.utc)`. To strip a timezone: `dt.astimezone(timezone.utc).replace(tzinfo=None)`."
keywords: python typeerror can't compare offset-naive and offset-aware datetimes subtract tzinfo timezone utc datetime.now utcnow django pandas tz_localize replace astimezone
related: [python-object-of-type-is-not-json-serializable, python-typeerror-unsupported-operand-types]
---
## What it means

A datetime is **naive** if `dt.tzinfo is None` and **aware** if it carries a timezone. Ordering comparisons (`<`, `>`, `min`, `sorted`) and subtraction between a naive and an aware value fail, because Python can't know which timezone the naive one is in. (`==` doesn't raise; it just returns `False`.) The subtraction version reads `can't subtract offset-naive and offset-aware datetimes`.

```python
from datetime import datetime, timezone
a = datetime.now()                 # naive
b = datetime.now(timezone.utc)     # aware
print(a.tzinfo, b.tzinfo)          # None UTC
a < b                              # TypeError
```

Aware values usually come from: database drivers (`timestamptz` in PostgreSQL), Django with `USE_TZ = True`, `datetime.fromisoformat("...+00:00")`, JWT/API parsers, and pandas columns with a timezone.

## Fix 1: make the naive side aware

Use aware "now":

```python
from datetime import datetime, timezone
now = datetime.now(timezone.utc)   # instead of datetime.now() or datetime.utcnow()
if expires_at < now:
    ...
```

`datetime.utcnow()` returns a *naive* value and is deprecated since Python 3.12.

If you have a naive value that you know represents UTC:

```python
dt = dt.replace(tzinfo=timezone.utc)
```

If it represents a local zone, attach that zone (Python 3.9+):

```python
from zoneinfo import ZoneInfo
dt = dt.replace(tzinfo=ZoneInfo("Europe/Berlin"))
```

## Fix 2: make the aware side naive

Only if your whole app works in naive UTC:

```python
naive_utc = aware.astimezone(timezone.utc).replace(tzinfo=None)
```

Calling `.replace(tzinfo=None)` without converting first just drops the offset and keeps the wall-clock time, which can shift the moment by hours.

## Fix 3: Django

With `USE_TZ = True` model fields are aware. Use Django's helper instead of `datetime.now()`:

```python
from django.utils import timezone
if obj.expires_at < timezone.now():
    ...
```

To convert a naive value: `timezone.make_aware(naive_dt)` (uses the current time zone).

## Fix 4: pandas

Comparing a tz-aware column with a naive `Timestamp` (or the reverse) raises a similar `TypeError`. Align them:

```python
df["ts"] = pd.to_datetime(df["ts"], utc=True)          # aware UTC
cutoff = pd.Timestamp("2026-01-01", tz="UTC")
recent = df[df["ts"] > cutoff]

# or remove the zone from an aware column
df["ts"] = df["ts"].dt.tz_convert("UTC").dt.tz_localize(None)
```

Use `tz_localize` to *attach* a zone to naive data and `tz_convert` to *change* the zone of aware data.

## Prevent it

Pick one rule and stick to it: aware UTC datetimes internally, convert to local time only for display. Store `timestamptz` (PostgreSQL) or UTC values in the database. Use the [Unix timestamp converter](/tools/unix-timestamp-converter/) to check what a stored epoch value means in UTC.
