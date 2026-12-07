---
error: "ERROR: more than one row returned by a subquery used as an expression"
error_full: |
  ERROR:  more than one row returned by a subquery used as an expression
  SQL state: 21000
cat: database
description: "A scalar subquery (one used where a single value is expected, e.g. after = or in the SELECT list) returned several rows. Make it return one row, or use IN / ANY / a JOIN."
tldr: "If you want any of several matches, change `= (SELECT ...)` to `IN (SELECT ...)` or `= ANY (SELECT ...)`. If you want one specific row, add `ORDER BY ... LIMIT 1` or an aggregate like `max()`. If the subquery should only ever match one row, find the duplicates with `GROUP BY ... HAVING count(*) > 1`."
keywords: postgres more than one row returned by a subquery used as an expression 21000 cardinality_violation scalar subquery limit 1 in any join update set subquery
related: [db-postgres-column-must-appear-in-the-group-by-clause, db-postgres-syntax-error-at-or-near, db-postgres-duplicate-key-value-violates-unique-constraint]
---
## What it means

A subquery in parentheses used as a *value* must produce at most one row and one column. Postgres raises SQLSTATE `21000` (cardinality_violation) at run time as soon as it gets a second row. The query may have worked for months and started failing once duplicate data appeared.

Typical places:

```sql
SELECT * FROM orders WHERE customer_id = (SELECT id FROM customers WHERE email = 'a@b.com');
SELECT o.id, (SELECT name FROM items i WHERE i.order_id = o.id) AS item FROM orders o;
UPDATE users SET plan = (SELECT plan FROM upgrades u WHERE u.user_id = users.id);
```

## Fix 1: you want rows matching any of the results

Use `IN` or `= ANY` instead of `=`:

```sql
SELECT * FROM orders
WHERE customer_id IN (SELECT id FROM customers WHERE email = 'a@b.com');
```

Or rewrite as a join (add `DISTINCT` if the join multiplies rows):

```sql
SELECT o.*
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE c.email = 'a@b.com';
```

## Fix 2: you want one specific row

Decide which row wins and say so:

```sql
SELECT o.id,
       (SELECT name FROM items i
        WHERE i.order_id = o.id
        ORDER BY i.created_at DESC
        LIMIT 1) AS latest_item
FROM orders o;
```

`LIMIT 1` without `ORDER BY` returns an arbitrary row; only use it when any match is fine.

## Fix 3: aggregate the rows

If you want all values combined, aggregate them inside the subquery so it returns a single row:

```sql
SELECT o.id,
       (SELECT string_agg(name, ', ') FROM items i WHERE i.order_id = o.id) AS items,
       (SELECT count(*)              FROM items i WHERE i.order_id = o.id) AS item_count
FROM orders o;
```

`array_agg()`, `max()`, `sum()` and `json_agg()` work the same way.

## Fix 4: UPDATE ... SET col = (subquery)

Use `UPDATE ... FROM` and make sure the joined table has one row per target row:

```sql
UPDATE users u
SET plan = up.plan
FROM (
  SELECT DISTINCT ON (user_id) user_id, plan
  FROM upgrades
  ORDER BY user_id, created_at DESC
) up
WHERE up.user_id = u.id;
```

## Fix 5: the subquery should be unique, but the data isn't

Find the duplicates:

```sql
SELECT email, count(*)
FROM customers
GROUP BY email
HAVING count(*) > 1;
```

Clean them up, then add a unique constraint so it can't happen again:

```sql
ALTER TABLE customers ADD CONSTRAINT customers_email_key UNIQUE (email);
```

## Note: set-returning functions

The same error appears with functions that return several rows used as a value, e.g. `WHERE id = (SELECT unnest(ids) FROM ...)`. Use `= ANY(ids)` with the array directly instead.
