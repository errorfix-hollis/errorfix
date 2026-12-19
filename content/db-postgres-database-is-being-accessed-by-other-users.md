---
error: "ERROR: database is being accessed by other users"
error_full: |
  ERROR:  database "mydb" is being accessed by other users
  DETAIL:  There is 1 other session using the database.
cat: database
description: "PostgreSQL refuses to DROP, RENAME or use as a template a database that has other open connections. Some session (your app, a GUI like pgAdmin/DBeaver, psql in another terminal, a connection pool) is still connected to it."
tldr: "On PostgreSQL 13+: `DROP DATABASE mydb WITH (FORCE);` or `dropdb --force mydb`. On older versions, connect to another database (e.g. `postgres`) and terminate the sessions first: `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'mydb' AND pid <> pg_backend_pid();`, then `DROP DATABASE mydb;`."
keywords: postgres postgresql database is being accessed by other users there is 1 other session using the database drop database with force dropdb --force pg_terminate_backend pg_stat_activity rename template1 createdb pgadmin django rails test database
related: [db-postgres-database-does-not-exist, db-postgres-sorry-too-many-clients-already, db-postgres-must-be-owner-of-table]
---
## What it means

`DROP DATABASE`, `ALTER DATABASE ... RENAME TO`, and `CREATE DATABASE ... TEMPLATE x` need the database to have **no other connections**. The DETAIL line tells you how many sessions are in the way (and sometimes mentions prepared transactions).

You also can't drop the database you're currently connected to; that gives a different error (`cannot drop the currently open database`). Run these commands while connected to `postgres` or another database.

## Step 1: see who is connected

```sql
SELECT pid, usename, application_name, client_addr, state, backend_start
FROM pg_stat_activity
WHERE datname = 'mydb';
```

`application_name` usually identifies the culprit: `pgAdmin 4`, `DBeaver`, `psql`, or your app/driver name.

## Fix 1: DROP ... WITH (FORCE) (PostgreSQL 13+)

```sql
DROP DATABASE mydb WITH (FORCE);
```

or from the shell:

```bash
dropdb --force mydb
```

This terminates the other sessions and drops the database in one step. Check your version with `SELECT version();`.

## Fix 2: terminate sessions manually (any version)

```sql
-- optional: stop new connections while you work
ALTER DATABASE mydb WITH ALLOW_CONNECTIONS false;

SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'mydb'
  AND pid <> pg_backend_pid();

DROP DATABASE mydb;
```

Without the `ALLOW_CONNECTIONS false` step, an app with a connection pool may reconnect between the terminate and the drop, and you get the error again. Terminating other users' sessions requires superuser or membership in `pg_signal_backend` (and you can't terminate superuser sessions without being superuser).

If you're keeping the database (e.g. for a rename), re-enable connections afterwards:

```sql
ALTER DATABASE mydb_new WITH ALLOW_CONNECTIONS true;
```

## Cause: a GUI or second terminal

pgAdmin and DBeaver keep connections open to every database you've browsed, even when idle. Disconnect from the database in the GUI (right-click → Disconnect) or close the tool. Also check for a forgotten `psql mydb` in another terminal.

## Cause: your app or test runner is still running

Dev servers, Celery/Sidekiq workers and connection poolers (PgBouncer) hold connections. Stop them before dropping, or use `WITH (FORCE)`. With PgBouncer, connections from the pooler show up with the pooler's address; `PAUSE mydb;` or restarting the pooler releases them.

## Cause: template database in use (CREATE DATABASE)

```
ERROR:  source database "template1" is being accessed by other users
```

`CREATE DATABASE` copies `template1` by default and needs it idle. Someone is connected to `template1` (often a GUI). Disconnect it, or create from `template0`:

```sql
CREATE DATABASE newdb TEMPLATE template0;
```

Django and Rails test setups that create/drop test databases hit both forms of this error when a previous test run or shell is still connected; close it and rerun.

## Cause: prepared transactions

If DETAIL says `There is 1 prepared transaction using the database.`, a two-phase-commit transaction is pending. Find it with `SELECT * FROM pg_prepared_xacts;` and finish it with `COMMIT PREPARED 'gid'` or `ROLLBACK PREPARED 'gid'` while connected to that database.
