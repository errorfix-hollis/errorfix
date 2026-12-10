---
error: "ERROR 1248 (42000): Every derived table must have its own alias"
error_full: |
  ERROR 1248 (42000): Every derived table must have its own alias
cat: database
description: "A subquery in the FROM clause (a \"derived table\") has no name. MySQL and MariaDB require an alias after the closing parenthesis, even if you never reference it."
tldr: "Add an alias after every subquery in `FROM` or `JOIN`: `SELECT COUNT(*) FROM (SELECT DISTINCT user_id FROM orders) AS t;`. Nested subqueries each need their own alias."
keywords: mysql error 1248 42000 every derived table must have its own alias subquery from clause alias mariadb select count distinct nested subquery join derived table
related: [db-mysql-error-1064-you-have-an-error-in-your-sql-syntax, db-mysql-error-1093-you-cant-specify-target-table-for-update-in-from-clause, db-postgres-subquery-in-from-must-have-an-alias]
---
## What it means

A **derived table** is a `SELECT` used as a table in `FROM` or `JOIN`. SQL needs a name for it so its columns can be referenced, and MySQL enforces that strictly:

```sql
SELECT COUNT(*) FROM (SELECT DISTINCT user_id FROM orders);
-- ERROR 1248 (42000): Every derived table must have its own alias
```

## Fix: add an alias

```sql
SELECT COUNT(*) FROM (SELECT DISTINCT user_id FROM orders) AS t;
```

`AS` is optional; `) t` works too. Use a meaningful name if you reference it:

```sql
SELECT u.name, o.total
FROM users u
JOIN (
    SELECT user_id, SUM(amount) AS total
    FROM orders
    GROUP BY user_id
) AS o ON o.user_id = u.id;
```

## Nested subqueries: each level needs one

```sql
-- wrong: the inner derived table has no alias
SELECT AVG(cnt) FROM (
    SELECT user_id, COUNT(*) AS cnt FROM (
        SELECT * FROM orders WHERE status = 'paid'
    )
    GROUP BY user_id
) AS per_user;

-- right
SELECT AVG(cnt) FROM (
    SELECT user_id, COUNT(*) AS cnt FROM (
        SELECT * FROM orders WHERE status = 'paid'
    ) AS paid
    GROUP BY user_id
) AS per_user;
```

Long queries are easier to check when formatted; paste them into the [SQL formatter](/tools/sql-formatter/) to see each parenthesis level.

## Columns of the derived table need names too

Expressions in the subquery should get column aliases so the outer query can use them:

```sql
SELECT t.month, t.revenue
FROM (
    SELECT DATE_FORMAT(created_at, '%Y-%m') AS month, SUM(amount) AS revenue
    FROM orders
    GROUP BY month
) AS t
ORDER BY t.month;
```

Without `AS revenue`, the column would be named `SUM(amount)` and you'd have to quote it with backticks.

## Subqueries that don't need an alias

Only subqueries in `FROM`/`JOIN` are derived tables. Subqueries in `WHERE`, `SELECT` or `IN (...)` don't take an alias:

```sql
SELECT * FROM users WHERE id IN (SELECT user_id FROM orders);
```

## Consider a CTE (MySQL 8.0+, MariaDB 10.2+)

Common table expressions name the result up front and are easier to read:

```sql
WITH paid AS (
    SELECT * FROM orders WHERE status = 'paid'
)
SELECT user_id, COUNT(*) FROM paid GROUP BY user_id;
```

## ORMs and query builders

If the SQL is generated (Laravel `fromSub`, `DB::table(DB::raw('(...)'))`, SQLAlchemy `subquery()`), make sure you pass an alias:

```php
DB::query()->fromSub($sub, 't')->count();
```

```python
sub = select(Order.user_id).distinct().subquery("t")
stmt = select(func.count()).select_from(sub)
```

SQLAlchemy generates an anonymous alias automatically when you call `.subquery()`; errors usually come from raw SQL strings.

## Same error elsewhere

PostgreSQL before version 16 reports `subquery in FROM must have an alias`; see [that page](/database/db-postgres-subquery-in-from-must-have-an-alias/).
