---
error: "ValueError: time data does not match format"
error_full: |
  ValueError: time data '2024-03-15 14:30:00' does not match format '%Y-%m-%d'
  ValueError: unconverted data remains:  14:30:00
cat: python
description: "datetime.strptime() (or pandas to_datetime) got a string whose layout differs from the format codes you passed. Here is how to read the message, match the format exactly, and handle mixed or ISO inputs."
tldr: "Make the format string match the input character for character, e.g. `datetime.strptime('2024-03-15 14:30:00', '%Y-%m-%d %H:%M:%S')`. Check `%m` (month) vs `%M` (minute), `%y` vs `%Y`, separators and day/month order. For ISO 8601 strings use `datetime.fromisoformat(s)`; for messy data in pandas use `pd.to_datetime(col, format=..., errors='coerce')`."
keywords: python valueerror time data does not match format strptime datetime unconverted data remains pandas to_datetime format codes %Y %m %d %H %M %S fromisoformat
related: [python-valueerror-invalid-literal-for-int-with-base-10, python-attributeerror-module-datetime-has-no-attribute-now, python-typeerror-cant-compare-offset-naive-and-offset-aware-datetimes]
---
## What it means

`datetime.strptime(string, format)` parses strictly: every character of the string must be consumed by the format. If anything differs (a separator, the order of fields, an extra time part) it raises `ValueError: time data '...' does not match format '...'`. If the format matches only the *start* of the string, you get the related `ValueError: unconverted data remains: ...`, which shows the leftover part.

The message prints both the input and the format, so compare them side by side.

## Cause 1: wrong format codes

The most common mix-ups:

| Code | Meaning | Example |
|------|---------|---------|
| `%Y` | 4-digit year | 2024 |
| `%y` | 2-digit year | 24 |
| `%m` | month number | 03 |
| `%M` | minute | 30 |
| `%d` | day of month | 15 |
| `%H` / `%I` | hour 24h / 12h (use `%p` for AM/PM) | 14 / 02 |
| `%b` / `%B` | month name short / full | Mar / March |
| `%f` | microseconds | 123456 |
| `%z` | UTC offset | +0200 |

```python
from datetime import datetime

datetime.strptime("2024-03-15 14:30:00", "%Y-%m-%d %H:%M:%S")
datetime.strptime("15/03/2024", "%d/%m/%Y")      # day first
datetime.strptime("03/15/24 2:30 PM", "%m/%d/%y %I:%M %p")
```

## Cause 2: extra data at the end (`unconverted data remains`)

The string has a time, milliseconds or a timezone the format does not cover:

```python
datetime.strptime("2024-03-15T14:30:00.123Z", "%Y-%m-%dT%H:%M:%S.%fZ")
```

Or keep only the part you need: `datetime.strptime(s[:10], "%Y-%m-%d")`.

## Cause 3: whitespace or hidden characters

Values from files, CSVs or user input often carry a trailing newline or spaces. `repr()` shows them:

```python
print(repr(s))                 # '2024-03-15\n'
datetime.strptime(s.strip(), "%Y-%m-%d")
```

## Cause 4: the input is ISO 8601

Use the built-in ISO parser instead of writing a format:

```python
datetime.fromisoformat("2024-03-15T14:30:00+02:00")
```

On Python 3.11+, `fromisoformat()` accepts most ISO 8601 forms, including a trailing `Z`. On older versions it only accepts the format produced by `isoformat()`, so replace the `Z` first: `s.replace("Z", "+00:00")`.

## Cause 5: mixed formats or bad rows in pandas

`pd.to_datetime` raises the same error when one row differs:

```python
import pandas as pd
df["date"] = pd.to_datetime(df["date"], format="%d/%m/%Y", errors="coerce")
bad = df[df["date"].isna()]    # rows that failed to parse
```

`errors="coerce"` turns unparseable values into `NaT` so you can inspect them. For day-first data without a fixed format, pass `dayfirst=True`.

## Cause 6: month or day names in another locale

`%b`/`%B`/`%a` match names in the current locale, so `"15 mars 2024"` fails on an English locale. Translate the names first or use a library such as `dateutil.parser.parse` for free-form input.

To turn epoch numbers into dates instead, see the [Unix timestamp converter](/tools/unix-timestamp-converter/).
