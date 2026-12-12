---
error: "ERROR 1406 (22001): Data too long for column"
error_full: |
  ERROR 1406 (22001): Data too long for column 'title' at row 1
cat: database
description: "You tried to store a value longer than the column allows, and MySQL is in strict mode, so it rejects the row instead of truncating it."
tldr: "Check the column with `SHOW CREATE TABLE t;` then widen it: `ALTER TABLE t MODIFY title VARCHAR(500) NOT NULL;` (or `TEXT` for long content). Keep strict mode on; validate or trim the value in your app if a hard limit is intended."
keywords: mysql error 1406 22001 data too long for column at row 1 varchar length text strict mode sql_mode STRICT_TRANS_TABLES mariadb alter table modify
related: [db-mysql-error-1366-incorrect-string-value, db-mysql-error-1062-duplicate-entry, db-postgres-value-too-long-for-type-character-varying]
---
## What it means

The value for the named column doesn't fit its declared type: a string longer than `VARCHAR(n)` / `CHAR(n)`, a blob bigger than `BLOB`, or text over `TEXT`'s 65,535-byte limit. With `STRICT_TRANS_TABLES` or `STRICT_ALL_TABLES` in `sql_mode` (the default in modern MySQL), the statement fails with 1406. Without strict mode MySQL silently cuts the value and only raises warning 1265 `Data truncated`.

The Postgres equivalent is `value too long for type character varying(n)`.

## Find the limit and the culprit

```sql
SHOW CREATE TABLE posts\G
SELECT @@sql_mode;
```

Then measure what you're inserting. `VARCHAR(n)` counts **characters**; `TEXT`/`BLOB` limits are in **bytes**:

```sql
SELECT CHAR_LENGTH('your value'), LENGTH('your value');   -- characters, bytes
```

## Fix 1: widen the column

```sql
ALTER TABLE posts MODIFY title VARCHAR(500) NOT NULL;
```

Repeat the existing attributes (`NOT NULL`, `DEFAULT`, `COMMENT`, charset) in `MODIFY`, otherwise they're dropped. For free-form content switch type:

| Type | Max size |
|---|---|
| `TEXT` | 65,535 bytes |
| `MEDIUMTEXT` | 16 MB |
| `LONGTEXT` | 4 GB |

A big `ALTER` on a large table rewrites it; schedule it or use an online schema change tool.

## Fix 2: the limit is intentional, validate in the app

If `username VARCHAR(30)` is a business rule, check length before inserting and return a proper validation error instead of letting the database throw. Or trim deliberately:

```sql
INSERT INTO posts (title) VALUES (LEFT(?, 255));
```

## Cause: multi-byte characters in TEXT columns

Emoji and many non-Latin characters take up to 4 bytes in `utf8mb4`. A `TEXT` column holds 65,535 bytes, which may be far fewer characters than you expect. Use `MEDIUMTEXT` if you store long multilingual content.

## Cause: ORM model and database out of sync

The model says `max_length=255` but an old migration created `VARCHAR(100)`, or the reverse. Compare the model with `SHOW CREATE TABLE` and generate a migration (Django `makemigrations`, Rails `change_column`, Laravel `->change()`, Prisma `@db.VarChar(500)` then `prisma migrate dev`).

## Cause: wrong data in the column

Sometimes the length is fine and the value is wrong: a whole JSON blob, a base64 image or an HTML page ending up in a `name` field because of a mapping bug. Log the value before blaming the schema.

## Cause: ENUM, SET and numeric columns

For an `ENUM` column, a value not in the list gives `1265 Data truncated for column` in strict mode, not 1406. For numeric types out of range the error is `1264 Out of range value`. Check `SHOW CREATE TABLE` for the column type.

## Don't just turn off strict mode

`SET GLOBAL sql_mode = ''` makes the error disappear, but MySQL then stores truncated data without telling your app. Fix the column size or the input instead.
