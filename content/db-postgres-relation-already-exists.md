---
error: "ERROR: relation already exists"
error_full: |
  ERROR:  relation "users" already exists
  SQL state: 42P07
  psycopg2.errors.DuplicateTable: relation "users" already exists
cat: database
description: "A CREATE TABLE, CREATE INDEX, CREATE SEQUENCE or CREATE VIEW used a name that's already taken in that schema. Usually a migration ran twice, or migration history doesn't match the database."
tldr: "Use `CREATE TABLE IF NOT EXISTS` / `CREATE INDEX IF NOT EXISTS` for idempotent scripts. If a migration tool fails, sync its history with the real schema (Django `python manage.py migrate app 0001 --fake`, Alembic `alembic stamp head`) rather than dropping tables. Remember that indexes, sequences, tables and views share one namespace per schema."
keywords: postgres postgresql error relation already exists 42p07 duplicatetable create table if not exists index already exists migration django fake alembic stamp sequence
related: [db-postgres-relation-does-not-exist, db-postgres-duplicate-key-value-violates-unique-constraint, db-postgres-must-be-owner-of-table]
---
## What it means

In PostgreSQL, "relation" means any table-like object: tables, indexes, sequences, views, materialized views and foreign tables. They all share **one namespace per schema**. `42P07 duplicate_table` means you tried to create one with a name that already exists in the target schema.

Find what has that name:

```sql
SELECT n.nspname AS schema, c.relname, c.relkind
FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE c.relname = 'users';
```

`relkind`: `r` table, `i` index, `S` sequence, `v` view, `m` materialized view, `p` partitioned table.

## Cause 1: the script runs more than once

Init scripts, seeders and Docker entrypoint SQL often run again on restart.

**Fix:** make them idempotent:

```sql
CREATE TABLE IF NOT EXISTS users (
    id   bigserial PRIMARY KEY,
    email text NOT NULL UNIQUE
);
CREATE INDEX IF NOT EXISTS users_email_idx ON users (email);
CREATE SEQUENCE IF NOT EXISTS invoice_seq;
CREATE OR REPLACE VIEW active_users AS SELECT * FROM users WHERE active;
```

`IF NOT EXISTS` only checks the name, not that the existing table has the same columns.

## Cause 2: migration history is out of sync

The table exists, but the migration tool thinks it hasn't been created (database restored from a dump, tables created manually, migrations table deleted, migrations squashed).

**Fix:** tell the tool the migration is already applied, after confirming the schema really matches:

```bash
# Django: mark migrations as applied without running them
python manage.py migrate myapp 0001 --fake
# or for initial migrations only when tables already exist
python manage.py migrate --fake-initial

# Alembic: set the current revision without running migrations
alembic stamp head

# Prisma: mark a migration as applied
npx prisma migrate resolve --applied 20240101000000_init
```

For Flyway on an existing database, use a baseline (`flyway baseline`). Avoid dropping tables in production to "fix" this.

## Cause 3: index or constraint name collision

Index names must be unique across the whole schema, not per table. Two tables with an index called `idx_created_at` conflict:

```
ERROR: relation "idx_created_at" already exists
```

Constraints that create indexes (`PRIMARY KEY`, `UNIQUE`) also create relations with the constraint's name. **Fix:** prefix index names with the table name (`orders_created_at_idx`), or omit the name and let PostgreSQL generate one.

## Cause 4: serial sequence left behind

Creating a table with `serial` creates `tablename_id_seq`. If a sequence with that name was left over (or created separately), the `CREATE TABLE` fails. Drop the orphaned sequence if nothing uses it:

```sql
DROP SEQUENCE IF EXISTS users_id_seq;
```

## Cause 5: wrong schema in search_path

The object exists in the schema your connection creates objects in (the first schema in `search_path`), even though you expected another. Check with `SHOW search_path;` and qualify names explicitly: `CREATE TABLE app.users (...)`.
