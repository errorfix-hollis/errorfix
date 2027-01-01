---
error: "ERROR: column reference \"id\" is ambiguous"
error_full: |
  ERROR:  column reference "id" is ambiguous
  LINE 1: SELECT id, name FROM users u JOIN orders o ON o.user_id = u.id;
                 ^
  ERROR:  column reference "id" is ambiguous
  DETAIL:  It could refer to either a PL/pgSQL variable or a table column.
cat: database
description: "PostgreSQL found more than one thing the name could mean: the same column in two joined tables, or, inside a PL/pgSQL function, a table column with the same name as a variable, parameter or RETURNS TABLE column."
tldr: "Qualify the column with its table alias (`u.id`, `o.id`). In PL/pgSQL functions, rename parameters/variables (e.g. `p_id`, `v_total`) so they don't match column names, qualify columns with the table alias, or add `#variable_conflict use_column` at the top of the function body."
keywords: postgres postgresql error column reference is ambiguous it could refer to either a pl/pgsql variable or a table column returns table join alias qualify variable_conflict use_column on conflict
related: [db-postgres-column-does-not-exist, db-postgres-syntax-error-at-or-near, db-mysql-error-1052-column-is-ambiguous]
---
## What it means

An unqualified name must resolve to exactly one thing. There are two situations where it doesn't, and the `DETAIL` line tells you which one you're in: a clash with a PL/pgSQL variable has one, a plain clash between joined tables doesn't.

## Cause 1: the same column in joined tables

```sql
SELECT id, name, total
FROM users u
JOIN orders o ON o.user_id = u.id;
-- ERROR: column reference "id" is ambiguous
```

Prefix every column with its alias:

```sql
SELECT u.id, u.name, o.id AS order_id, o.total
FROM users u
JOIN orders o ON o.user_id = u.id;
```

The `LINE` / caret output points at the first ambiguous name, but check the WHERE, GROUP BY and ORDER BY clauses too. Joining with `USING (user_id)` merges that one column so it can be referenced unqualified.

## Cause 2: a PL/pgSQL variable has the same name as a column

```sql
CREATE FUNCTION get_user(p_id int)
RETURNS TABLE (id int, email text) AS $$
BEGIN
  RETURN QUERY SELECT id, email FROM users WHERE id = p_id;
END;
$$ LANGUAGE plpgsql;
-- SELECT * FROM get_user(1);
-- ERROR: column reference "id" is ambiguous
-- DETAIL: It could refer to either a PL/pgSQL variable or a table column.
```

Parameters, `DECLARE`d variables, and the output columns of `RETURNS TABLE (...)` are all variables inside the body. Here the output column `id` clashes with `users.id`. PL/pgSQL raises this error rather than guess. Note it only appears when the function runs, not when you create it.

**Fix A: qualify the columns.**

```sql
RETURN QUERY SELECT u.id, u.email FROM users u WHERE u.id = p_id;
```

A parameter can also be qualified with the function name (`get_user.p_id`).

**Fix B: rename the variables.** A naming convention (`p_` for parameters, `v_` for variables, distinct output names) avoids the problem entirely. Changing the output column names of an existing function needs a `DROP FUNCTION` first (`CREATE OR REPLACE` fails with `cannot change return type of existing function`), and dropping it also drops its grants:

```sql
DROP FUNCTION IF EXISTS get_user(int);
CREATE FUNCTION get_user(p_id int)
RETURNS TABLE (user_id int, user_email text) AS $$
BEGIN
  RETURN QUERY SELECT u.id, u.email FROM users u WHERE u.id = p_id;
END;
$$ LANGUAGE plpgsql;
```

**Fix C: tell PL/pgSQL which to prefer.**

```sql
CREATE OR REPLACE FUNCTION get_user(p_id int)
RETURNS TABLE (id int, email text) AS $$
#variable_conflict use_column
BEGIN
  RETURN QUERY SELECT id, email FROM users WHERE id = p_id;
END;
$$ LANGUAGE plpgsql;
```

`#variable_conflict use_column` makes column names win; `use_variable` makes variables win. Explicit names (Fix A/B) are clearer.

## Cause 3: ON CONFLICT inside a function

A common trap is upserting in a function that returns a column with the same name as the conflict target:

```sql
INSERT INTO counters (name, hits) VALUES (p_name, 1)
ON CONFLICT (name) DO UPDATE SET hits = counters.hits + 1;
```

If `name` is also an output column or variable, `ON CONFLICT (name)` is ambiguous. Use `ON CONFLICT ON CONSTRAINT counters_name_key` (the unique constraint's name, see `\d counters`), or rename the variable. In `DO UPDATE`, refer to the proposed row as `EXCLUDED.col` and the existing row with the table name.

## Cause 4: ORM-generated joins

Query builders add joins and then emit `WHERE "status" = $1`. Qualify the column in code (`where('users.status', ...)`, or in SQLAlchemy use `User.status` rather than a string). If a long generated query is hard to read, paste it into the [SQL formatter](/tools/sql-formatter/).
