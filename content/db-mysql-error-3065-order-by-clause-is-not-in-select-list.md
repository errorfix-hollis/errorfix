---
error: "ERROR 3065 (HY000): Expression #1 of ORDER BY clause is not in SELECT list ... this is incompatible with DISTINCT"
error_full: |
  ERROR 3065 (HY000): Expression #1 of ORDER BY clause is not in SELECT list, references column 'shop.orders.created_at' which is not in SELECT list; this is incompatible with DISTINCT
cat: database
description: "You used SELECT DISTINCT and ORDER BY a column that isn't selected. MySQL can't know which of the duplicate rows' values to sort by, so it rejects the query."
tldr: "Add the ORDER BY column to the SELECT list, or replace DISTINCT with GROUP BY and order by an aggregate: `SELECT customer_id FROM orders GROUP BY customer_id ORDER BY MAX(created_at) DESC;`"
keywords: mysql error 3065 expression of order by clause is not in select list incompatible with distinct only_full_group_by group by max order by mysql 5.7 8.0
related: [db-mysql-error-1055-only-full-group-by, db-mysql-error-1064-you-have-an-error-in-your-sql-syntax, db-mysql-error-1054-unknown-column-in-field-list]
---
## What it means

```sql
SELECT DISTINCT customer_id
FROM orders
ORDER BY created_at DESC;      -- ERROR 3065
```

`DISTINCT` collapses many orders into one row per `customer_id`. Each collapsed row has many different `created_at` values, so "sort by created_at" is ambiguous. MySQL 5.7.5 and later reject it with the default SQL mode. PostgreSQL rejects the same query with *"for SELECT DISTINCT, ORDER BY expressions must appear in select list"*.

Decide what you actually want to sort by, then use one of the fixes below.

## Fix 1: select the ORDER BY column too

If including it is fine (it doesn't break the uniqueness you want):

```sql
SELECT DISTINCT customer_id, created_at
FROM orders
ORDER BY created_at DESC;
```

Be aware this returns one row per *(customer_id, created_at)* pair, so customers can appear several times.

## Fix 2: GROUP BY with an aggregate (usual answer)

"Distinct customers, most recent first":

```sql
SELECT customer_id, MAX(created_at) AS last_order
FROM orders
GROUP BY customer_id
ORDER BY last_order DESC;
```

You don't have to return the aggregate:

```sql
SELECT customer_id
FROM orders
GROUP BY customer_id
ORDER BY MAX(created_at) DESC;
```

Use `MIN()` for "first seen" order, `COUNT(*)` for "most orders" and so on.

## Fix 3: sort by an expression that is selected

If the ORDER BY column is a function of selected columns, write the same expression in both places, or order by the alias:

```sql
SELECT DISTINCT LOWER(email) AS email_lc
FROM users
ORDER BY email_lc;
```

## Fix 4: ORMs and query builders

Frameworks often add `DISTINCT` automatically (for joins or pagination) while keeping your `ORDER BY`. Typical cases:

- Laravel `->distinct()->orderBy('created_at')`: select the column, or switch to `groupBy` + `orderByRaw('MAX(created_at) DESC')`.
- Pagination helpers over joined collections: order by a column of the main table that is in the select list.

Enable the general query log or print the generated SQL to see the real query.

## Don't disable the SQL mode as a fix

Changing `sql_mode` (for example removing `ONLY_FULL_GROUP_BY`) is often suggested for GROUP BY errors, but even where a looser mode lets a query like this run, MySQL picks an arbitrary row's value to sort by, so the order can be wrong or change between runs. Rewrite the query instead. The related GROUP BY error is explained in [ERROR 1055 only_full_group_by](/database/db-mysql-error-1055-only-full-group-by/).

For checking long generated queries, paste them into the [SQL formatter](/tools/sql-formatter/).
