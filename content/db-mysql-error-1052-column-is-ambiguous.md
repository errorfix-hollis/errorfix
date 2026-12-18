---
error: "ERROR 1052 (23000): Column 'id' in field list is ambiguous"
error_full: |
  ERROR 1052 (23000): Column 'id' in field list is ambiguous
  ERROR 1052 (23000): Column 'created_at' in where clause is ambiguous
  ERROR 1052 (23000): Column 'name' in order clause is ambiguous
cat: database
description: "Your query joins two or more tables that each have a column with that name, and you referred to it without saying which table you mean."
tldr: "Prefix the column with its table or alias: `SELECT u.id, o.id AS order_id FROM users u JOIN orders o ON o.user_id = u.id WHERE u.created_at > ...`. Do it in SELECT, WHERE, ON, GROUP BY and ORDER BY. Give duplicate output columns distinct aliases."
keywords: mysql error 1052 23000 column in field list is ambiguous where clause is ambiguous order clause on clause join table alias qualify column name mariadb laravel
related: [db-mysql-error-1054-unknown-column-in-field-list, db-mysql-error-1064-you-have-an-error-in-your-sql-syntax, db-postgres-column-reference-is-ambiguous]
---
## What it means

When a query reads from several tables, an unqualified column name must match exactly one of them. If `users` and `orders` both have `id`, then `SELECT id` could mean either, and MySQL refuses to guess. The message says where it found the problem:

| Message part | Where to look |
|---|---|
| `in field list` | the SELECT list |
| `in where clause` | WHERE |
| `in on clause` | a JOIN ... ON condition |
| `in order clause` | ORDER BY |
| `in group statement` | GROUP BY |

Columns like `id`, `name`, `status`, `created_at` and `updated_at` exist in most tables, so they cause this most often.

## Fix 1: qualify the column with a table alias

```sql
-- Fails
SELECT id, name, total
FROM users
JOIN orders ON orders.user_id = users.id
WHERE created_at > '2026-01-01';

-- Works
SELECT u.id, u.name, o.total
FROM users AS u
JOIN orders AS o ON o.user_id = u.id
WHERE o.created_at > '2026-01-01';
```

Once you add aliases, qualify every column; it also protects the query when someone later adds a same-named column to the other table (a query that worked yesterday can start failing after a migration for exactly this reason).

## Fix 2: you need both columns

Select both, with distinct names:

```sql
SELECT u.id AS user_id, o.id AS order_id, o.created_at AS ordered_at
FROM users u
JOIN orders o ON o.user_id = u.id;
```

Without aliases, many client libraries return a row as a map keyed by column name, and one `id` silently overwrites the other.

## Fix 3: ORDER BY and GROUP BY

```sql
SELECT u.name, COUNT(*) AS orders
FROM users u
JOIN orders o ON o.user_id = u.id
GROUP BY u.id, u.name
ORDER BY u.name;
```

You can also order by an output alias that's unique, e.g. `ORDER BY orders DESC`.

## Fix 4: join with USING

If the join column has the same name in both tables, `USING` merges it into one column, which you can then reference without a prefix:

```sql
SELECT customer_id, c.name, o.total
FROM customers c
JOIN orders o USING (customer_id);
```

Other shared columns still need prefixes.

## Fix 5: ORM and query-builder queries

Frameworks add joins for you, and then a `where('status', ...)` becomes ambiguous. Qualify it in code:

```php
// Laravel
User::join('orders', 'orders.user_id', '=', 'users.id')
    ->where('users.status', 'active')
    ->select('users.*', 'orders.total')
    ->get();
```

The same goes for `orderBy('created_at')` after a join, and for global scopes that filter on a column name without a table.

Formatting a long join makes it easier to spot unqualified names; try the [SQL formatter](/tools/sql-formatter/).

## Note on self-joins

When a table is joined to itself, aliases are mandatory:

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;
```
