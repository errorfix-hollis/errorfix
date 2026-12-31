---
error: "ERROR: syntax error at or near"
error_full: |
  ERROR:  syntax error at or near "user"
  LINE 1: SELECT * FROM user WHERE id = 1;
                        ^
cat: database
description: "PostgreSQL couldn't parse the statement. The quoted word and the caret show where parsing failed. The real mistake is at that spot or just before it. Common causes are reserved words used as names, MySQL-only syntax, a wrong placeholder style, and trailing commas."
tldr: "Look at the token in quotes and the text just before it. Quote reserved words used as identifiers (`SELECT * FROM \"user\"`), replace MySQL syntax (backticks, `AUTO_INCREMENT`), use your driver's placeholders (`$1` in node-postgres, `%s` in psycopg) and don't use placeholders for table or column names. Remove trailing commas before `)` or `FROM`."
keywords: postgres postgresql error syntax error at or near line reserved keyword user order group quote identifier backtick mysql auto_increment placeholder $1 %s trailing comma psql
related: [db-postgres-column-does-not-exist, db-postgres-relation-does-not-exist, db-mysql-error-1064-you-have-an-error-in-your-sql-syntax]
---
## What it means

The parser read your SQL token by token and hit one that can't appear at that point. It reports that token (`at or near "user"`), and psql also prints the line with a `^` under it. The actual mistake is either that token or something right **before** it: a missing comma, an extra comma, or an unclosed parenthesis or quote.

Long queries are much easier to read once formatted. Paste them into the [SQL formatter](/tools/sql-formatter/) to spot misplaced commas and parentheses.

## Cause 1: a reserved word used as a table or column name

`user`, `order`, `group`, `table`, `select`, `limit`, `offset` and others are reserved:

```sql
SELECT * FROM user;                 -- syntax error at or near "user"
SELECT id, order FROM purchases;    -- syntax error at or near "order"
```

**Fix:** quote the identifier with double quotes, or rename it:

```sql
SELECT * FROM "user";
SELECT id, "order" FROM purchases;
ALTER TABLE "user" RENAME TO users;  -- better long-term
```

Double-quoted names are case-sensitive: `"User"` and `"user"` are different tables.

## Cause 2: MySQL syntax in PostgreSQL

| MySQL | PostgreSQL |
|---|---|
| `` `name` `` (backticks) | `"name"` |
| `id INT AUTO_INCREMENT PRIMARY KEY` | `id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY` (or `SERIAL`) |
| `LIMIT 10, 20` (error: `LIMIT #,# syntax is not supported`) | `LIMIT 20 OFFSET 10` |
| `INSERT ... ON DUPLICATE KEY UPDATE` | `INSERT ... ON CONFLICT (col) DO UPDATE SET ...` |
| `ENGINE=InnoDB` at the end of CREATE TABLE | remove it |
| `UNSIGNED` | remove it (use a `CHECK (col >= 0)` constraint if needed) |

Strings use single quotes. `"text"` is an identifier in PostgreSQL, so `WHERE name = "bob"` gives `column "bob" does not exist`, not a syntax error. Use `'bob'`.

## Cause 3: the wrong placeholder style

Each driver has its own placeholder syntax, and the wrong one reaches the server as invalid SQL:

```js
// node-postgres: $1, $2 ...
await client.query('SELECT * FROM users WHERE id = $1', [id]);
```

```python
# psycopg2 / psycopg 3: %s (or %(name)s)
cur.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```

`?` placeholders (from SQLite/MySQL examples) don't work with these drivers.

## Cause 4: a placeholder used for a table or column name

Parameters can only stand in for *values*. This fails with `syntax error at or near "$1"`:

```js
client.query('SELECT * FROM $1', [tableName]);
```

**Fix:** check the identifier against a list of allowed names in code, then insert it with proper quoting: `pg-format`'s `%I` in Node, or `psycopg.sql.Identifier` in Python:

```python
from psycopg2 import sql
cur.execute(sql.SQL("SELECT * FROM {}").format(sql.Identifier(table)))
```

## Cause 5: commas, parentheses and semicolons

```sql
SELECT id, name, FROM users;            -- near "FROM": trailing comma
CREATE TABLE t (id int, name text,);    -- near ")": trailing comma
SELECT id FROM a SELECT id FROM b;      -- near "SELECT": missing ;
```

A missing semicolon in a script makes the error point at the *start of the next statement*. A missing closing parenthesis can push the error to the very end of the statement (`syntax error at end of input`), and a missing closing quote gives its own message, `unterminated quoted string at or near "'..."`.

## Cause 6: features from a newer PostgreSQL version

Syntax added in a later release, for example `MERGE` (PostgreSQL 15), fails as a syntax error on older servers. Check with `SELECT version();`.
