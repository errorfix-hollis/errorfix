---
error: "FOREIGN KEY constraint failed"
error_full: |
  sqlite3.IntegrityError: FOREIGN KEY constraint failed
  SQLITE_CONSTRAINT_FOREIGNKEY: FOREIGN KEY constraint failed
cat: database
description: "SQLite refused a change that would leave a row pointing to a parent that doesn't exist. Insert the parent first, delete the children first, or use ON DELETE CASCADE."
tldr: "On INSERT or UPDATE, the parent row doesn't exist: create it first. On DELETE, other rows still reference it: delete those first or define the key with `ON DELETE CASCADE`. SQLite doesn't name the constraint, so use `PRAGMA foreign_key_list(tablename);` to see what a table references."
keywords: sqlite foreign key constraint failed sqlite3.integrityerror sqlite_constraint_foreignkey pragma foreign_keys foreign_key_check on delete cascade python
related: [db-sqlite-unique-constraint-failed, db-postgres-violates-foreign-key-constraint, db-mysql-error-1452-cannot-add-or-update-a-child-row]
---
## What it means

A foreign key says "this value must exist in that other table". Your statement would break that rule. SQLite doesn't say which key or row is involved, so start by listing the keys of the table:

```sql
PRAGMA foreign_key_list(orders);
```

Each row shows the parent table, the child column (`from`), the parent column (`to`) and the `on_delete` action.

The examples use:

```sql
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT);
CREATE TABLE orders (
  id INTEGER PRIMARY KEY,
  user_id INTEGER REFERENCES users(id)
);
```

## Cause 1: the parent row doesn't exist

```sql
INSERT INTO orders (user_id) VALUES (99);   -- fails if there is no user 99
SELECT id FROM users WHERE id = 99;         -- check
```

Insert the user first, then the order. In import scripts, load parent tables before child tables. If the relation is optional, insert `NULL`, which is always accepted unless the column is `NOT NULL`. A placeholder such as `0` or an empty string isn't.

With text keys, the values must match exactly. By default `'bob'` doesn't match `'Bob'`, and a trailing space counts as well.

## Cause 2: deleting a row that is still referenced

```sql
DELETE FROM users WHERE id = 1;             -- fails if orders point to user 1

DELETE FROM orders WHERE user_id = 1;       -- children first
DELETE FROM users WHERE id = 1;
```

Changing the parent's id or dropping the parent table fails for the same reason.

To delete children automatically, declare it in the table:

```sql
user_id INTEGER REFERENCES users(id) ON DELETE CASCADE
```

## Cause 3: adding CASCADE to an existing table

SQLite can't alter an existing foreign key, so rebuild the table. Back up the database file first:

```sql
PRAGMA foreign_keys = OFF;
BEGIN;
CREATE TABLE orders_new (
  id INTEGER PRIMARY KEY,
  user_id INTEGER REFERENCES users(id) ON DELETE CASCADE
);
INSERT INTO orders_new SELECT * FROM orders;
DROP TABLE orders;
ALTER TABLE orders_new RENAME TO orders;
PRAGMA foreign_key_check;
COMMIT;
PRAGMA foreign_keys = ON;
```

`foreign_key_check` should return no rows. Recreate any indexes and triggers the old table had, since they're dropped with it.

## Cause 4: it fails at COMMIT

With `PRAGMA defer_foreign_keys = ON` or a `DEFERRABLE INITIALLY DEFERRED` key, the check waits until commit. The bad row came from an earlier statement. The transaction stays open, so you can insert the missing parent and commit again, or roll back.

## Cause 5: it works in one program but fails in another

Enforcement is off by default and is set per connection. One tool may have quietly inserted bad rows while your app, which turns it on, now fails. Check and enable it on every connection:

```python
import sqlite3
conn = sqlite3.connect("app.db")
conn.execute("PRAGMA foreign_keys = ON")
```

Do this right after connecting. Inside an open transaction the pragma does nothing and gives no error.

Find rows that are already broken:

```sql
PRAGMA foreign_key_check;
```

It returns the child table, the rowid, the parent table and the key number.

## Watch out for REPLACE

`REPLACE INTO users ...` deletes the old row and inserts a new one. With `ON DELETE CASCADE`, that silently deletes the user's orders. Use an upsert instead:

```sql
INSERT INTO users (id, name) VALUES (1, 'Ann')
ON CONFLICT(id) DO UPDATE SET name = excluded.name;
```
