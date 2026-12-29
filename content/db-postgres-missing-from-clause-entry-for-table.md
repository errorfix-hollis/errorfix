---
error: "ERROR: missing FROM-clause entry for table"
error_full: |
  ERROR:  missing FROM-clause entry for table "u"
  LINE 1: ....name, o.total FROM users JOIN orders o ON o.user_id = u.id;
                                                                    ^
cat: database
description: "PostgreSQL found a table name or alias in your query (like `u.name`) that isn't defined in that query's FROM clause. Usually a missing or mismatched alias, a table referenced in the wrong subquery, or MySQL-style UPDATE/DELETE joins. Here's how to fix each."
tldr: "Every `x.column` needs `x` to appear in the FROM/JOIN of the same query level, as a table name or alias. Add the alias (`FROM users u`), or use the alias consistently: once you write `FROM users u`, refer to `u.id`, not `users.id`. For UPDATE with joins use `UPDATE t SET ... FROM other o WHERE o.id = t.other_id`; for DELETE use `DELETE FROM t USING other o WHERE ...`."
keywords: postgres postgresql missing from-clause entry for table alias join update from delete using subquery scope quoted identifier case orm sqlalchemy
related: [db-postgres-column-does-not-exist, db-postgres-syntax-error-at-or-near, db-postgres-relation-does-not-exist]
---
## What it means

In `table.column`, the part before the dot must name something in the `FROM` list of the *same* query (or an outer query, for correlated subqueries). PostgreSQL reports `missing FROM-clause entry` when it doesn't. It's PostgreSQL's equivalent of MySQL's `Unknown column 'u.name' in 'field list'`. The caret in `LINE 1:` points at one unknown reference. PostgreSQL checks `JOIN` conditions before the select list, so it isn't always the first one in the text.

## Cause 1: alias used but never defined

```sql
SELECT u.name, o.total
FROM users                      -- no alias "u"
JOIN orders o ON o.user_id = u.id;
```

Fix: define it.

```sql
SELECT u.name, o.total
FROM users u
JOIN orders o ON o.user_id = u.id;
```

## Cause 2: table name used after giving it an alias

Once a table has an alias, the original name is no longer visible in that query:

```sql
SELECT users.name FROM users u;
-- ERROR:  invalid reference to FROM-clause entry for table "users"
-- HINT:  Perhaps you meant to reference the table alias "u".
SELECT u.name FROM users u;     -- ok
```

The wording differs slightly (`invalid reference to`), but it's the same mistake: use the alias everywhere.

## Cause 3: a JOIN condition referencing a table that comes later

`ON` can only use tables joined so far:

```sql
SELECT *
FROM a
JOIN b ON b.id = c.b_id          -- c isn't joined yet
JOIN c ON c.a_id = a.id;
```

Reorder the joins, or move the condition into the later `ON`.

## Cause 4: UPDATE or DELETE with a join (MySQL syntax)

MySQL's `UPDATE a JOIN b ...` doesn't exist in PostgreSQL. Use `UPDATE ... FROM`:

```sql
-- PostgreSQL
UPDATE orders o
SET status = 'vip'
FROM users u
WHERE u.id = o.user_id
  AND u.tier = 'gold';
```

Don't repeat the target table in `FROM`; that creates a second, unrelated copy. For DELETE, use `USING`:

```sql
DELETE FROM sessions s
USING users u
WHERE u.id = s.user_id
  AND u.deleted_at IS NOT NULL;
```

Also, in the `SET` list the column on the left must not be qualified: `SET status = ...`, not `SET o.status = ...` (that gives a different error).

## Cause 5: referencing an inner subquery's table from outside

A subquery's tables are only visible inside it; the outer query sees the subquery's alias and output columns:

```sql
SELECT t.total, x.id                 -- x is inside the subquery
FROM (SELECT x.id, sum(amount) AS total FROM payments x GROUP BY x.id) t;

SELECT t.id, t.total                 -- use the subquery alias
FROM (SELECT x.id, sum(amount) AS total FROM payments x GROUP BY x.id) t;
```

The same applies to CTEs (`WITH`): refer to the CTE's name, and include it in the `FROM` of the query that uses it.

## Cause 6: quoted identifiers and case

PostgreSQL folds unquoted names to lowercase. In `FROM "Users" U`, the alias `U` is unquoted, so it becomes `u`; a later `"U".id` (quoted, uppercase) then refers to a name that doesn't exist. Be consistent: avoid quoting, or quote everywhere.

## Cause 7: ORM-generated queries

With SQLAlchemy, Django or similar, this often means a filter refers to a model that isn't joined into the query. Add the join explicitly (e.g. SQLAlchemy `select(User).join(User.orders).where(Order.total > 100)`) and log the generated SQL to see what's missing. Paste long queries into the [SQL formatter](/tools/sql-formatter/) to make the FROM/JOIN structure easier to read.
