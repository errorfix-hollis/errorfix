---
error: "sqlite3.OperationalError: near \"X\": syntax error"
error_full: |
  Traceback (most recent call last):
    File "app.py", line 9, in <module>
      cur.execute("CREATE TABLE order (id INTEGER PRIMARY KEY, total REAL)")
  sqlite3.OperationalError: near "order": syntax error
cat: database
description: "SQLite's parser stopped at the word shown in quotes. Usually it's a reserved word used as a name, a placeholder used for a table or column name, a MySQL-only feature, or syntax your SQLite version is too old for. Here's how to spot which."
tldr: "Look at the token in `near \"...\"`: quote reserved words as identifiers (`\"order\"`), never use `?` for table/column names, replace MySQL syntax (`AUTO_INCREMENT` becomes `INTEGER PRIMARY KEY AUTOINCREMENT`, `ON DUPLICATE KEY UPDATE` becomes `ON CONFLICT ... DO UPDATE`), and check `sqlite3.sqlite_version` for newer features like `RETURNING` or `DROP COLUMN` (3.35+)."
keywords: sqlite3 operationalerror near syntax error sqlite reserved word order group placeholder table name auto_increment autoincrement on conflict upsert returning drop column right join sqlite version python
related: [db-sqlite-no-such-table, db-mysql-error-1064-you-have-an-error-in-your-sql-syntax, db-postgres-syntax-error-at-or-near]
---
## What it means

SQLite reads the statement left to right and reports the first token it can't fit into its grammar. The text after `near` is that token, or `near ")"` / `incomplete input` when something is missing just before it. The mistake is at or just before that word.

Print the exact SQL that runs (string formatting often produces something different than you think):

```python
print(repr(sql))
```

Paste it into the [SQL formatter](/tools/sql-formatter/) to see the structure.

## Cause 1: a reserved word used as a table or column name

`order`, `group`, `select`, `where`, `index`, `table`, `values`, `key`... are keywords:

```sql
CREATE TABLE order (id INTEGER PRIMARY KEY);     -- near "order": syntax error
SELECT id, group FROM users;                    -- near "group": syntax error
```

**Fix:** rename (best: `orders`, `user_group`) or quote with double quotes:

```sql
CREATE TABLE "order" (id INTEGER PRIMARY KEY);
SELECT id, "group" FROM users;
```

## Cause 2: placeholders for table or column names

Parameters (`?`, `:name`) can only stand for **values**:

```python
cur.execute("SELECT * FROM ? WHERE id = ?", (table, 1))   # near "?": syntax error
```

**Fix:** check the name against an allow-list, then insert it into the string:

```python
allowed = {"users", "orders"}
if table not in allowed:
    raise ValueError(table)
cur.execute(f'SELECT * FROM "{table}" WHERE id = ?', (1,))
```

## Cause 3: MySQL or Postgres syntax

| Other database | SQLite |
|---|---|
| `id INT AUTO_INCREMENT PRIMARY KEY` | `id INTEGER PRIMARY KEY AUTOINCREMENT` (or just `INTEGER PRIMARY KEY`) |
| `INSERT ... ON DUPLICATE KEY UPDATE x = 1` | `INSERT ... ON CONFLICT(id) DO UPDATE SET x = excluded.x` |
| `` `backticks` `` | `"double quotes"` (backticks are accepted, but standard quotes are safer) |
| `SHOW TABLES` | `SELECT name FROM sqlite_master WHERE type='table'` (or `.tables` in the CLI) |
| `DESCRIBE users` | `PRAGMA table_info(users)` |
| `ALTER TABLE t MODIFY col ...` | not supported: recreate the table |

`SHOW`, `DESCRIBE` and `MODIFY` all produce `near "...": syntax error`.

## Cause 4: your SQLite library is older than the feature

Python, Android and many tools bundle their own SQLite. Check its version:

```python
import sqlite3
print(sqlite3.sqlite_version)     # the SQLite library, not the Python module
```

```bash
sqlite3 --version
```

Minimum versions for commonly hit features:

- `ON CONFLICT ... DO UPDATE` (upsert): 3.24.0
- `ALTER TABLE ... RENAME COLUMN`: 3.25.0
- Window functions (`OVER (...)`): 3.25.0
- `ALTER TABLE ... DROP COLUMN`: 3.35.0
- `RETURNING`: 3.35.0
- `RIGHT JOIN` / `FULL OUTER JOIN`: 3.39.0

On older versions these fail with `near "...": syntax error`. Upgrade the SQLite library (newer OS/Python build, or `pysqlite3-binary` in Python) or rewrite the query.

## Cause 5: string-built SQL with quotes in the data

```python
name = "O'Brien"
cur.execute(f"INSERT INTO users(name) VALUES ('{name}')")   # near "Brien": syntax error
```

**Fix:** use parameters for every value. This also prevents SQL injection:

```python
cur.execute("INSERT INTO users(name) VALUES (?)", (name,))
```

## Cause 6: plain typos

Missing comma between columns, trailing comma before `)`, `WHERE` before `JOIN`, an unclosed quote or parenthesis (`incomplete input`). The token after `near` points straight at these.
