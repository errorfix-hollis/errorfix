---
error: "ERROR: invalid byte sequence for encoding \"UTF8\""
error_full: |
  ERROR:  invalid byte sequence for encoding "UTF8": 0xe9 0x0a
  CONTEXT:  COPY t, line 2

  ERROR:  invalid byte sequence for encoding "UTF8": 0x00
cat: database
description: "PostgreSQL expected UTF-8 but the data is in another encoding, such as Windows-1252, or contains a NUL byte. Declare the file's real encoding in COPY or convert the file with iconv."
tldr: "Tell COPY the real encoding: `COPY t FROM '/path/data.csv' WITH (FORMAT csv, HEADER, ENCODING 'WIN1252');`, or convert first: `iconv -f WINDOWS-1252 -t UTF-8 data.csv > data-utf8.csv`. If the byte is `0x00`, remove the NUL bytes, because PostgreSQL text can't store them."
keywords: postgres postgresql invalid byte sequence for encoding UTF8 0x00 0xe9 0x93 0xff copy csv import latin1 win1252 client_encoding iconv psql
related: [python-unicodedecodeerror-utf-8, db-mysql-error-1366-incorrect-string-value, db-postgres-syntax-error-at-or-near]
---
## What it means

PostgreSQL validates incoming text. Your client said the data is UTF-8, but these bytes aren't valid UTF-8. The hex values are a good clue:

| Bytes in the error | Likely cause |
|---|---|
| `0xe9`, `0xe8`, `0xfc` and similar | accented letters in Latin-1 or Windows-1252 |
| `0x93`, `0x94` | curly quotes in Windows-1252 |
| `0xff` at line 1 | a UTF-16 file |
| `0x00` | a NUL byte in the data |

For `COPY`, the `CONTEXT` line gives the line number. On Linux and macOS, `file` makes a guess at the encoding:

```bash
file data.csv
```

## Fix 1: declare the encoding in COPY

The server converts the data for you:

```sql
\copy customers FROM 'data.csv' WITH (FORMAT csv, HEADER, ENCODING 'WIN1252')
```

Use `WIN1252` for files exported from Windows programs. Don't pick `LATIN1` just because the error goes away: it accepts every byte except NUL, so curly quotes from a Windows file are stored as invisible control characters. Check a few rows with accents and quotes after importing.

## Fix 2: convert the file first

```bash
iconv -f WINDOWS-1252 -t UTF-8 data.csv > data-utf8.csv
```

For a UTF-16 file:

```bash
iconv -f UTF-16 -t UTF-8 data.csv > data-utf8.csv
```

To test whether a file is valid UTF-8:

```bash
iconv -f UTF-8 -t UTF-8 data.csv > /dev/null && echo valid
```

Avoid `iconv -c`, which silently deletes the characters it can't convert: `café` becomes `caf`.

## Fix 3: a .sql file run with psql

Set the client encoding to match the file:

```bash
PGCLIENTENCODING=WIN1252 psql -d mydb -f dump.sql
```

Or put this at the top of the file:

```sql
SET client_encoding = 'WIN1252';
```

This changes only how the client's bytes are read. The database itself stays in its own encoding, which `SHOW server_encoding;` displays.

## Fix 4: the byte is 0x00

This isn't an encoding problem. PostgreSQL `text` and `varchar` can't contain a NUL character in any encoding. Strip it from the file:

```bash
tr -d '\000' < data.csv > clean.csv
```

Or in application code before the query:

```python
value = value.replace("\x00", "")
```

If a file is full of NUL bytes, it's probably UTF-16, so convert it as in Fix 2 instead. If the data is really binary (an image or a hash), store it in a `bytea` column and pass it as bytes.

Don't rely on psql to catch this. In our test with psql 16, `\copy` cut the value off at the NUL without an error, while a server-side `COPY` reported it.

## Fix 5: the file mixes encodings

If one encoding fixes some lines and breaks others, the file was probably joined from several sources. List the lines that aren't valid UTF-8 (GNU grep, in a UTF-8 locale):

```bash
grep -naxv '.*' data.csv
```

Convert the source files separately and then join them.
