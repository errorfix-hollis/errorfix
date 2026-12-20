---
error: "ERROR: cannot drop the currently open database"
error_full: |
  mydb=# DROP DATABASE mydb;
  ERROR:  cannot drop the currently open database
cat: database
description: "PostgreSQL won't drop the database your own session is connected to. Connect to a different database (such as `postgres`) and run `DROP DATABASE` from there."
tldr: "Switch databases first: in psql run `\\c postgres` and then `DROP DATABASE mydb;`. Or from the shell: `dropdb mydb` (it connects to the `postgres` maintenance database). If other sessions are still connected, use `DROP DATABASE mydb WITH (FORCE);` on PostgreSQL 13+."
keywords: postgres postgresql error cannot drop the currently open database drop database psql \c dropdb with force maintenance database
related: [db-postgres-database-is-being-accessed-by-other-users, db-postgres-database-does-not-exist, db-postgres-must-be-owner-of-table]
---
## What it means

A PostgreSQL connection is always attached to exactly one database, and a database can't be removed while you're inside it. The prompt shows where you are: `mydb=#` means your session is connected to `mydb`.

## Fix 1: connect to another database in psql

```sql
\c postgres
DROP DATABASE mydb;
```

Any database other than the target works; `postgres` exists by default for exactly this kind of maintenance. `template1` also exists, but avoid leaving sessions in it, because it blocks `CREATE DATABASE` (which copies `template1`).

## Fix 2: use `dropdb` from the shell

```bash
dropdb mydb
dropdb -h localhost -U postgres mydb
dropdb --if-exists mydb
```

`dropdb` connects to the `postgres` database by default, so it never hits this error. Use `--maintenance-db=other` if `postgres` doesn't exist on your server.

## Fix 3: in application code / migration tools

If your app's connection string points to `mydb` and the code runs `DROP DATABASE mydb`, it fails the same way. Open a separate connection to `postgres` for the drop:

```python
import psycopg2

conn = psycopg2.connect(dbname="postgres", user="postgres", host="localhost")
conn.autocommit = True          # DROP DATABASE can't run inside a transaction
with conn.cursor() as cur:
    cur.execute("DROP DATABASE IF EXISTS mydb")
conn.close()
```

Note the `autocommit`: without it you get `DROP DATABASE cannot run inside a transaction block`.

GUI tools (pgAdmin, DBeaver) have the same rule: close query tabs connected to that database or run the drop from a connection to `postgres`.

## Next error: other sessions are connected

Once you're out of the database, you may see:

```
ERROR:  database "mydb" is being accessed by other users
DETAIL:  There is 1 other session using the database.
```

On PostgreSQL 13 and later, force it (this terminates those connections):

```sql
DROP DATABASE mydb WITH (FORCE);
```

```bash
dropdb --force mydb
```

On older versions, terminate the sessions first:

```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'mydb' AND pid <> pg_backend_pid();
DROP DATABASE mydb;
```

See [database is being accessed by other users](/database/db-postgres-database-is-being-accessed-by-other-users/) for preventing reconnects while you drop.

## Permissions

Only the database owner or a superuser can drop it. If you get `must be owner of database mydb`, connect as that role (`psql -U postgres`) or have the owner run the command.
