---
error: "ERROR 1093 (HY000): You can't specify target table for update in FROM clause"
error_full: |
  ERROR 1093 (HY000): You can't specify target table 'users' for update in FROM clause
cat: database
description: "MySQL doesn't allow an UPDATE or DELETE to read the same table in a subquery of its WHERE or SET clause. Rewrite it as a multi-table JOIN, or force the subquery to be materialized in a derived table."
tldr: "Rewrite with a JOIN: `DELETE u1 FROM users u1 JOIN users u2 ON u1.email = u2.email AND u1.id > u2.id;` or wrap the subquery in a derived table: `... WHERE id IN (SELECT id FROM (SELECT id FROM users WHERE ...) AS t)`."
keywords: mysql error 1093 you can't specify target table for update in from clause delete subquery same table derived table join mariadb delete duplicates
related: [db-mysql-error-1064-you-have-an-error-in-your-sql-syntax, db-mysql-error-1062-duplicate-entry, db-mysql-error-1451-cannot-delete-or-update-a-parent-row]
---
## What it means

This query fails in MySQL (and MariaDB):

```sql
DELETE FROM users
WHERE id IN (SELECT id FROM users WHERE last_login < '2024-01-01');
```

MySQL won't modify a table while reading it in a subquery of the same statement, because the result could depend on rows already changed. PostgreSQL and SQL Server accept such queries; MySQL needs them rewritten.

## Fix 1: use a multi-table DELETE / UPDATE with a JOIN

This is usually the clearest and fastest rewrite.

Delete duplicate rows, keeping the lowest `id` per email:

```sql
DELETE u1
FROM users u1
JOIN users u2
  ON u1.email = u2.email
 AND u1.id > u2.id;
```

Update from an aggregate of the same table:

```sql
-- fails: UPDATE orders SET is_latest = 1
--        WHERE id IN (SELECT MAX(id) FROM orders GROUP BY customer_id);
UPDATE orders o
JOIN (SELECT MAX(id) AS id FROM orders GROUP BY customer_id) latest
  ON o.id = latest.id
SET o.is_latest = 1;
```

Note the multi-table syntax doesn't allow `ORDER BY` or `LIMIT`.

## Fix 2: wrap the subquery in a derived table

Putting the subquery inside another `SELECT ... FROM (...) AS alias` makes MySQL build a temporary result first:

```sql
DELETE FROM users
WHERE id IN (
  SELECT id FROM (
    SELECT id FROM users WHERE last_login < '2024-01-01'
  ) AS t
);
```

The alias (`AS t`) is required; without it you get `ERROR 1248: Every derived table must have its own alias`.

The optimizer can *merge* a simple derived table back into the outer query, which can bring the error back (the MySQL manual mentions this for the `derived_merge` optimizer switch; on MySQL 8.4 the query above works as written). Derived tables containing `DISTINCT`, `GROUP BY`, aggregates or `LIMIT` can't be merged, so adding one of those (e.g. `SELECT DISTINCT id ...`) forces materialization. MySQL 8 also accepts the `NO_MERGE` optimizer hint, placed in the `SELECT` that reads from the derived table: `SELECT /*+ NO_MERGE(t) */ id FROM (...) AS t`.

## Fix 3: simplify the WHERE clause

Often the subquery isn't needed at all:

```sql
-- instead of WHERE id IN (SELECT id FROM users WHERE status = 'banned')
DELETE FROM users WHERE status = 'banned';
```

## Fix 4: two steps with a temporary table

For complex logic, or very large deletes you want to batch:

```sql
CREATE TEMPORARY TABLE to_delete AS
  SELECT id FROM users WHERE last_login < '2024-01-01';

DELETE users FROM users JOIN to_delete USING (id);
DROP TEMPORARY TABLE to_delete;
```

## Before running destructive fixes

Run the JOIN as a `SELECT` first to see which rows match:

```sql
SELECT u1.* FROM users u1 JOIN users u2 ON u1.email = u2.email AND u1.id > u2.id;
```

and do it inside a transaction (`START TRANSACTION; ... ROLLBACK;`) on InnoDB tables if you want to double-check. The [SQL formatter](/tools/sql-formatter/) makes long nested queries easier to read.
