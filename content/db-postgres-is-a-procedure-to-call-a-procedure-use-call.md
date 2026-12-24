---
error: "ERROR: is a procedure HINT: To call a procedure, use CALL."
error_full: |
  ERROR:  archive_orders(integer) is a procedure
  LINE 1: SELECT archive_orders(30);
                 ^
  HINT:  To call a procedure, use CALL.
cat: database
description: "PostgreSQL 11+ separates procedures (CREATE PROCEDURE) from functions, and procedures can't be called with SELECT. Use CALL, or turn the routine into a function if you need a return value inside a query."
tldr: "Call it with `CALL archive_orders(30);` instead of `SELECT archive_orders(30);`. From drivers, send a plain `CALL ...` statement (psycopg: `cur.execute(\"CALL archive_orders(%s)\", (30,))`, not `callproc`). If you need it in a SELECT, recreate it as `CREATE FUNCTION ... RETURNS ...`."
keywords: postgres postgresql error is a procedure hint to call a procedure use call select procedure function create procedure psycopg2 callproc jdbc callablestatement npgsql is not a procedure to call a function use select
related: [db-postgres-function-does-not-exist, db-postgres-syntax-error-at-or-near, db-postgres-current-transaction-is-aborted]
---
## What it means

Since PostgreSQL 11 there are two kinds of routines:

- **Functions** (`CREATE FUNCTION`): return a value, used in expressions: `SELECT f(1);`, `SELECT * FROM f(1);`
- **Procedures** (`CREATE PROCEDURE`): invoked as a statement with `CALL p(1);`. They don't take part in expressions, but they can `COMMIT` and `ROLLBACK` inside their body.

Calling a procedure with `SELECT` gives this error. The mirror image is:

```text
ERROR:  f(integer) is not a procedure
HINT:  To call a function, use SELECT.
```

Check what you have:

```sql
SELECT proname, prokind FROM pg_proc WHERE proname = 'archive_orders';
-- prokind: f = function, p = procedure, a = aggregate, w = window
```

In psql, `\df archive_orders` shows the type in the `Type` column (`func` or `proc`).

## Fix 1: use CALL

```sql
CALL archive_orders(30);
```

Named arguments work too: `CALL archive_orders(days => 30);`

## Fix 2: calling from application code

Send `CALL` as an ordinary statement.

Python (psycopg2 / psycopg 3):

```python
cur.execute("CALL archive_orders(%s)", (30,))
conn.commit()
```

`cursor.callproc()` in psycopg2 runs `SELECT * FROM name(...)`, so it only works for functions.

Java (JDBC):

```java
try (PreparedStatement ps = conn.prepareStatement("CALL archive_orders(?)")) {
    ps.setInt(1, 30);
    ps.execute();
}
```

The JDBC escape syntax `{call archive_orders(?)}` is translated by pgjdbc into a `SELECT` by default, which fails for procedures. Use a plain `CALL` statement as above, or set the connection property `escapeSyntaxCallMode=callIfNoReturn` (or `call`) so `{call ...}` is sent as `CALL`.

Node (pg):

```js
await client.query("CALL archive_orders($1)", [30]);
```

## Fix 3: you need a result in a query

Procedures can return values only through `INOUT`/`OUT` parameters (CALL returns them as a single row). If you want to use the result in `SELECT`, `WHERE` or `JOIN`, make it a function:

```sql
DROP PROCEDURE archive_orders(integer);

CREATE FUNCTION archive_orders(days integer)
RETURNS integer
LANGUAGE plpgsql AS $$
DECLARE n integer;
BEGIN
  DELETE FROM orders WHERE created_at < now() - make_interval(days => days);
  GET DIAGNOSTICS n = ROW_COUNT;
  RETURN n;
END $$;

SELECT archive_orders(30);
```

Keep it a procedure if it needs `COMMIT` in the middle (batch jobs), since functions can't control transactions.

## Fix 4: transaction control errors after switching to CALL

`COMMIT` inside a procedure only works when `CALL` is not inside an explicit transaction block started by the client. If you get `invalid transaction termination`, run the `CALL` in autocommit mode (psycopg: `conn.autocommit = True`) rather than inside `BEGIN ... COMMIT`.
