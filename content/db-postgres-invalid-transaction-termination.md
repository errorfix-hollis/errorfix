---
error: "ERROR: invalid transaction termination"
error_full: |
  ERROR:  invalid transaction termination
  CONTEXT:  PL/pgSQL function process_batches() line 8 at COMMIT
  SQL state: 2D000
cat: database
description: "PostgreSQL rejected a COMMIT or ROLLBACK inside a procedure or DO block because it isn't allowed in that context, most often because your client wrapped the CALL in a transaction. Here's when transaction control works and how to fix each case."
tldr: "Transaction control (`COMMIT`/`ROLLBACK`) only works in a procedure (not a function) called with `CALL` outside an explicit transaction block. Run the `CALL` in autocommit mode: in psycopg `conn.autocommit = True`, in JDBC `setAutoCommit(true)`, in psql don't wrap it in `BEGIN`. Remove `SET` clauses from the procedure definition, and convert functions that need to commit into procedures."
keywords: postgres invalid transaction termination 2d000 commit inside procedure plpgsql call autocommit psycopg2 jdbc function cannot commit do block set clause cannot commit while a subtransaction is active
related: [db-postgres-is-a-procedure-to-call-a-procedure-use-call, db-postgres-current-transaction-is-aborted, db-postgres-function-does-not-exist]
---
## What it means

Since PostgreSQL 11, procedures (`CREATE PROCEDURE`) and `DO` blocks can run `COMMIT` and `ROLLBACK`. This only works when the server is free to end the current transaction. If something outside the procedure owns the transaction, the server raises `invalid transaction termination` (SQLSTATE `2D000`) at the `COMMIT`/`ROLLBACK` line shown in `CONTEXT`.

Transaction control is allowed only when:

- it's a **procedure** or `DO` block, not a function
- it was invoked with `CALL` (or `DO`) **directly**, not from inside a function or a query
- the `CALL` is **not inside an explicit transaction block** (`BEGIN ... `)
- the procedure has no `SET` clause in its definition

## Cause 1: the client opened a transaction (most common)

Many drivers start a transaction implicitly before your first statement. The `CALL` then runs inside it and can't commit.

psycopg2 / psycopg 3:

```python
conn = psycopg2.connect(dsn)
conn.autocommit = True
with conn.cursor() as cur:
    cur.execute("CALL process_batches()")
```

JDBC:

```java
conn.setAutoCommit(true);
try (CallableStatement cs = conn.prepareCall("CALL process_batches()")) {
    cs.execute();
}
```

psql is in autocommit mode by default, so just don't wrap the call:

```sql
-- Fails
BEGIN;
CALL process_batches();
COMMIT;

-- Works
CALL process_batches();
```

Check that `\set AUTOCOMMIT off` isn't in your `~/.psqlrc`. GUI tools (DBeaver, DataGrip, pgAdmin) have a manual-commit/auto-commit toggle; switch to auto-commit for the call. Migration tools often run each migration in a transaction too; run such procedures outside the migration or use the tool's option to disable the transaction for that migration.

## Cause 2: it's a function, not a procedure

Functions always run inside the caller's transaction and can never commit:

```sql
CREATE FUNCTION cleanup() RETURNS void LANGUAGE plpgsql AS $$
BEGIN
  DELETE FROM logs WHERE created < now() - interval '30 days';
  COMMIT;   -- invalid transaction termination
END $$;
```

Rewrite it as a procedure and use `CALL`:

```sql
CREATE PROCEDURE cleanup() LANGUAGE plpgsql AS $$
BEGIN
  DELETE FROM logs WHERE created < now() - interval '30 days';
  COMMIT;
END $$;

CALL cleanup();
```

If you call the procedure from inside a function (or via `SELECT`), the same restriction applies: the outer function owns the transaction.

## Cause 3: SET clause on the procedure

```sql
CREATE PROCEDURE p() LANGUAGE plpgsql
SET search_path = app   -- prevents COMMIT inside p
AS $$ ... $$;
```

Remove the `SET` clause and set the option inside the body instead, e.g. `PERFORM set_config('search_path', 'app', true);` after each `COMMIT` if needed, or schema-qualify the table names.

## Related: cannot commit while a subtransaction is active

A `BEGIN ... EXCEPTION ... END` block in PL/pgSQL runs as a subtransaction, so a `COMMIT` inside it fails with this sibling error. Move the `COMMIT` outside the block that has the `EXCEPTION` clause:

```sql
FOR r IN SELECT id FROM batches LOOP
  BEGIN
    PERFORM handle_batch(r.id);
  EXCEPTION WHEN others THEN
    RAISE WARNING 'batch % failed: %', r.id, SQLERRM;
  END;
  COMMIT;   -- outside the exception block: allowed
END LOOP;
```
