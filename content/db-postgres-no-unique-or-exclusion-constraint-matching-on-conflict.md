---
error: "ERROR: there is no unique or exclusion constraint matching the ON CONFLICT specification"
error_full: |
  ERROR:  there is no unique or exclusion constraint matching the ON CONFLICT specification
  SQL state: 42P10
cat: database
description: "`INSERT ... ON CONFLICT (cols)` needs a unique index or constraint on exactly those columns. Postgres couldn't find one that matches the conflict target you wrote."
tldr: "Create a unique constraint on exactly the conflict columns: `ALTER TABLE users ADD CONSTRAINT users_email_key UNIQUE (email);` (dedupe first if it fails). For a partial unique index, repeat its WHERE: `ON CONFLICT (email) WHERE deleted_at IS NULL`. For an expression index, use the same expression: `ON CONFLICT (lower(email))`."
keywords: postgres postgresql there is no unique or exclusion constraint matching the on conflict specification upsert insert on conflict do update do nothing unique index 42P10 prisma partial index
related: [db-postgres-duplicate-key-value-violates-unique-constraint, db-postgres-syntax-error-at-or-near, db-postgres-relation-does-not-exist]
---
## What it means

For an upsert like:

```sql
INSERT INTO users (email, name) VALUES ('a@x.com', 'Ann')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name;
```

Postgres must find a **unique index** (a `PRIMARY KEY`, `UNIQUE` constraint or `CREATE UNIQUE INDEX`) whose columns are exactly `(email)`, in any order. It uses that index to detect the conflict. If none matches, the statement fails before inserting anything.

See what unique indexes the table has:

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'users';
```

or `\d users` in psql.

## Cause 1: no unique constraint on the column at all

A plain (non-unique) index doesn't count. Add a unique constraint:

```sql
ALTER TABLE users ADD CONSTRAINT users_email_key UNIQUE (email);
```

If that fails with `could not create unique index ... Key (email)=(...) is duplicated`, remove duplicates first:

```sql
DELETE FROM users a
USING users b
WHERE a.email = b.email AND a.id > b.id;
```

## Cause 2: the column list doesn't match exactly

A unique constraint on `(tenant_id, email)` does **not** match `ON CONFLICT (email)`, and a unique index on `(email)` doesn't match `ON CONFLICT (tenant_id, email)`. The conflict target must be the same set of columns as some unique index. Change either the query or the constraint:

```sql
ON CONFLICT (tenant_id, email) DO UPDATE ...
```

## Cause 3: partial unique index

```sql
CREATE UNIQUE INDEX users_email_active ON users (email) WHERE deleted_at IS NULL;
```

To use it, the conflict target must include a matching predicate:

```sql
INSERT INTO users (email, name) VALUES ('a@x.com', 'Ann')
ON CONFLICT (email) WHERE deleted_at IS NULL
DO UPDATE SET name = EXCLUDED.name;
```

## Cause 4: expression index

For `CREATE UNIQUE INDEX ON users (lower(email));` the target must use the same expression:

```sql
ON CONFLICT (lower(email)) DO NOTHING;
```

## Fix 5: name the constraint instead

If the table has a unique *constraint* (not just an index), you can reference it by name:

```sql
ON CONFLICT ON CONSTRAINT users_email_key DO NOTHING;
```

This only works for constraints, not for indexes created with `CREATE UNIQUE INDEX`.

## Cause 6: wrong table or schema

The constraint might exist in another environment or schema. Migrations that add the unique index may not have run on this database, or `search_path` points to a different `users` table. Check with `SELECT current_database(), current_schema();` and the index query above.

## ORMs

Prisma `upsert`, Sequelize `upsert`, SQLAlchemy `on_conflict_do_update(index_elements=[...])` and Django `bulk_create(update_conflicts=True, unique_fields=[...])` generate `ON CONFLICT` clauses. The fields you pass (or the model's unique fields) must correspond to a real unique index in the database, not just in the model definition. Run your migrations after marking a field unique.
