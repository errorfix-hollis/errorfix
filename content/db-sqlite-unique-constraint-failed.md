---
error: "UNIQUE constraint failed"
error_full: |
  sqlite3.IntegrityError: UNIQUE constraint failed: users.email
  SQLITE_CONSTRAINT: UNIQUE constraint failed: users.email
cat: database
description: "An INSERT or UPDATE would create a second row with the same value in a column (or column set) that has a UNIQUE or PRIMARY KEY constraint."
tldr: "Find the existing row: `SELECT * FROM users WHERE email = ?;`. If duplicates are expected, use an upsert: `INSERT INTO users(email, name) VALUES(?, ?) ON CONFLICT(email) DO UPDATE SET name = excluded.name;` or `INSERT OR IGNORE`. Don't set explicit ids for INTEGER PRIMARY KEY columns."
keywords: sqlite unique constraint failed integrityerror sqlite_constraint_unique primary key insert or ignore insert or replace on conflict do update upsert django prisma sqlalchemy
related: [db-sqlite-database-is-locked, db-postgres-duplicate-key-value-violates-unique-constraint, db-mysql-error-1062-duplicate-entry]
---
## What it means

The text after the colon names the column(s): `users.email`, or `orders.user_id, orders.product_id` for a composite constraint. A row with that value already exists, or the same statement/batch contains the value twice. The constraint comes from `UNIQUE`, `PRIMARY KEY`, or a `CREATE UNIQUE INDEX`.

Same problem in other databases: MySQL `1062 Duplicate entry`, Postgres `duplicate key value violates unique constraint`.

## Find what clashes

```sql
-- the existing row
SELECT * FROM users WHERE email = 'a@example.com';

-- duplicates inside data you're about to import (staging table)
SELECT email, COUNT(*) FROM staging GROUP BY email HAVING COUNT(*) > 1;

-- which indexes are unique
PRAGMA index_list('users');
```

Remember SQLite compares text case-sensitively by default: `A@x.com` and `a@x.com` are different unless the column uses `COLLATE NOCASE`.

## Fix 1: upsert when the row may already exist

SQLite 3.24.0 and newer support `ON CONFLICT ... DO UPDATE`:

```sql
INSERT INTO users (email, name)
VALUES ('a@example.com', 'Ann')
ON CONFLICT(email) DO UPDATE SET name = excluded.name;
```

To skip duplicates silently:

```sql
INSERT OR IGNORE INTO users (email, name) VALUES ('a@example.com', 'Ann');
-- or: ... ON CONFLICT(email) DO NOTHING;
```

`INSERT OR REPLACE` also works, but it **deletes** the old row and inserts a new one: the rowid can change, unspecified columns reset to defaults, and `ON DELETE` actions can fire. Prefer `DO UPDATE`.

## Fix 2: don't insert explicit primary keys

`UNIQUE constraint failed: users.id` usually means the code or a fixture sets `id` manually and it collides with an existing row. Leave `INTEGER PRIMARY KEY` out of the insert and SQLite assigns the next rowid:

```python
cur.execute("INSERT INTO users (email) VALUES (?)", (email,))
new_id = cur.lastrowid
```

## Fix 3: handle it in application code

Python:

```python
import sqlite3
try:
    conn.execute("INSERT INTO users (email) VALUES (?)", (email,))
    conn.commit()
except sqlite3.IntegrityError as e:
    if "UNIQUE constraint failed" in str(e):
        return "Email already registered"
    raise
```

Check-then-insert (`SELECT` first, then `INSERT`) is racy with concurrent writers; catching the error or using an upsert is safer.

## Framework variants

- **Django**: `django.db.utils.IntegrityError: UNIQUE constraint failed: app_user.username`. Use `Model.objects.get_or_create(...)` or `update_or_create(...)`. During tests, look for fixtures or factories reusing the same value.
- **Prisma**: error code `P2002` "Unique constraint failed on the fields". Use `prisma.user.upsert({ where, update, create })`.
- **SQLAlchemy**: `sqlalchemy.exc.IntegrityError`; call `session.rollback()` after catching it before using the session again.

## Fix 4: the migration adds a unique index to existing data

Creating a unique index fails if the table already has duplicates. Clean them first, keeping the lowest rowid:

```sql
DELETE FROM users
WHERE rowid NOT IN (SELECT MIN(rowid) FROM users GROUP BY email);
CREATE UNIQUE INDEX idx_users_email ON users(email);
```

Back up the database file before running deletes.
