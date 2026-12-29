---
error: "ERROR: must be owner of table"
error_full: |
  ERROR:  must be owner of table users
  ERROR:  must be owner of relation users
cat: database
description: "Only the owner of a table (or a superuser, or a member of the owning role) may ALTER, DROP or index it. GRANT ALL does not make you the owner."
tldr: "Run the statement as the table owner, or have the owner/superuser transfer it: `ALTER TABLE users OWNER TO app_user;`. For a whole schema use `REASSIGN OWNED BY old_role TO app_user;`. Or grant the owning role to your user: `GRANT old_role TO app_user;`."
keywords: postgres postgresql error must be owner of table relation alter table owner to reassign owned migration permission grant role superuser
related: [db-postgres-permission-denied-for-table, db-postgres-permission-denied-for-schema-public, db-postgres-role-does-not-exist]
---
## What it means

In PostgreSQL every table, sequence, view and function has an **owner** role. Some operations are reserved for the owner and cannot be granted with `GRANT`, including:

- `ALTER TABLE` (add/drop columns, add constraints, rename)
- `DROP TABLE`
- `CREATE INDEX` on the table
- `COMMENT ON TABLE`, `ALTER TABLE ... OWNER TO`

So even `GRANT ALL PRIVILEGES ON users TO app_user` is not enough to run a migration that alters `users`. This is the classic situation where tables were created by `postgres` (e.g. restored from a dump) and the app's migration user later tries to change them.

Find the current owner:

```sql
SELECT tablename, tableowner FROM pg_tables WHERE tablename = 'users';
```

or `\dt users` in psql.

## Fix 1: transfer ownership to the role that runs migrations

Connect as the current owner or a superuser:

```sql
ALTER TABLE users OWNER TO app_user;
```

Indexes and sequences that belong to a column (`serial`/identity) move with the table. You can't change such a sequence on its own: PostgreSQL answers `cannot change owner of sequence`. Standalone sequences, views and functions have their own owners, so change those separately (`ALTER SEQUENCE order_numbers OWNER TO app_user;`).

## Fix 2: transfer everything owned by a role

To move all objects that `postgres` (or an old role) owns in the **current database**:

```sql
REASSIGN OWNED BY old_owner TO app_user;
```

Run it in each database concerned. Be careful with `REASSIGN OWNED BY postgres`: if `postgres` is the role that created the cluster, it fails with `cannot reassign ownership of objects owned by role postgres because they are required by the database system`. In that case, change owners per table with a loop:

```sql
DO $$
DECLARE r record;
BEGIN
  FOR r IN SELECT tablename FROM pg_tables WHERE schemaname = 'public' LOOP
    EXECUTE format('ALTER TABLE public.%I OWNER TO app_user', r.tablename);
  END LOOP;
END $$;
```

## Fix 3: make the user a member of the owning role

Members of the owning role can act as owner. Useful when several users should manage the same tables:

```sql
CREATE ROLE app_owner NOLOGIN;
ALTER TABLE users OWNER TO app_owner;
GRANT app_owner TO app_user, migrator;
```

If the role was created with `NOINHERIT`, the member must run `SET ROLE app_owner;` first.

## Fix 4: restore dumps without the original owners

When restoring a dump made on another server, skip ownership so all objects belong to the restoring user:

```bash
pg_restore --no-owner --role=app_user -d mydb dump.backup
```

For a plain SQL dump, create it with `pg_dump --no-owner` and run it as `app_user`.

## Fix 5: managed databases (RDS, Cloud SQL, Azure)

The admin user on managed services is not a true superuser. It can still run `ALTER TABLE ... OWNER TO` if it is a member of both the current owner role and the new owner role, and if the new owner has `CREATE` on the schema. Grant those first:

```sql
GRANT old_owner TO admin_user;
GRANT app_user TO admin_user;
GRANT CREATE ON SCHEMA public TO app_user;
ALTER TABLE users OWNER TO app_user;
```
