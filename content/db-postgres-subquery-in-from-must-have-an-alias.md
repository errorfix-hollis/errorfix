---
error: "ERROR: subquery in FROM must have an alias"
error_full: |
  ERROR:  subquery in FROM must have an alias
  LINE 1: SELECT count(*) FROM (SELECT DISTINCT user_id FROM orders);
                               ^
  HINT:  For example, FROM (SELECT ...) [AS] foo.
cat: database
description: "Before PostgreSQL 16, every subquery (derived table) in the FROM clause needs a name. Add an alias after the closing parenthesis."
tldr: "Name the subquery: `SELECT count(*) FROM (SELECT DISTINCT user_id FROM orders) AS t;`. The `AS` keyword is optional. PostgreSQL 16 and later accept subqueries without an alias, so upgrading also removes the error, but adding an alias works on all versions."
keywords: postgres postgresql subquery in from must have an alias derived table alias as t select from select count distinct postgres 16 mysql every derived table must have its own alias
related: [db-postgres-syntax-error-at-or-near, db-postgres-more-than-one-row-returned-by-a-subquery-used-as-an-expression, db-postgres-column-must-appear-in-the-group-by-clause]
---
## What it means

A subquery in `FROM` acts as a temporary table (a *derived table*). The SQL standard and PostgreSQL up to version 15 require that it has a name so its columns can be referenced. The [SQL formatter](/tools/sql-formatter/) helps spot where the subquery ends when the query is long.

Wrong:

```sql
SELECT count(*) FROM (SELECT DISTINCT user_id FROM orders);
```

Right:

```sql
SELECT count(*) FROM (SELECT DISTINCT user_id FROM orders) AS t;
-- AS is optional
SELECT count(*) FROM (SELECT DISTINCT user_id FROM orders) t;
```

## Fix 1: add an alias to every derived table

Nested subqueries each need their own alias:

```sql
SELECT avg(order_count)
FROM (
    SELECT user_id, count(*) AS order_count
    FROM (SELECT * FROM orders WHERE status = 'paid') AS paid
    GROUP BY user_id
) AS per_user;
```

Also give computed columns names (`count(*) AS order_count`) so the outer query can refer to them.

## Fix 2: subqueries in JOIN

The same rule applies to joined subqueries:

```sql
SELECT u.email, s.total
FROM users u
JOIN (
    SELECT user_id, sum(amount) AS total
    FROM payments
    GROUP BY user_id
) AS s ON s.user_id = u.id;
```

## Fix 3: VALUES lists in FROM

A `VALUES` list used as a table also needs an alias, usually with column names:

```sql
SELECT *
FROM (VALUES (1, 'a'), (2, 'b')) AS v(id, code);
```

## Fix 4: queries built by ORMs or migrated from other databases

Raw SQL written for SQL Server or copied from tools that don't require aliases fails on older PostgreSQL. Add aliases in the raw SQL. In SQLAlchemy, call `.subquery("name")` or `.alias("name")` on subqueries; most ORMs generate aliases automatically when you use their subquery API.

## PostgreSQL 16 and later

PostgreSQL 16 made the alias optional for subqueries in `FROM`, so the original query works there. Check your server version:

```sql
SELECT version();
```

If your code must run on several versions (local dev on 16+, production on 14), keep adding aliases.

MySQL has an equivalent rule with a different message: `Every derived table must have its own alias`. The fix is the same.
