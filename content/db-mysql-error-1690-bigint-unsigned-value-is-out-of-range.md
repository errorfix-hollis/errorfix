---
error: "ERROR 1690 (22003): BIGINT UNSIGNED value is out of range"
error_full: |
  ERROR 1690 (22003): BIGINT UNSIGNED value is out of range in '(`shop`.`products`.`stock` - `shop`.`products`.`reserved`)'
cat: database
description: "An arithmetic expression involving an UNSIGNED column produced a negative number (or overflowed). In MySQL, subtracting from an unsigned value gives an unsigned result, so `3 - 5` can't be represented and the query fails."
tldr: "Cast to signed before subtracting: `CAST(stock AS SIGNED) - CAST(reserved AS SIGNED)`. Or avoid negatives: `IF(stock > reserved, stock - reserved, 0)` / `GREATEST(stock, reserved) - reserved`. If negative values are legitimate, change the column type to signed (`ALTER TABLE ... MODIFY ... INT`) or enable the `NO_UNSIGNED_SUBTRACTION` SQL mode."
keywords: mysql error 1690 22003 bigint unsigned value is out of range subtraction unsigned column negative result cast as signed no_unsigned_subtraction sql_mode mariadb timestamp difference
related: [db-mysql-error-1264-out-of-range-value-for-column, db-mysql-error-1064-you-have-an-error-in-your-sql-syntax, db-mysql-error-1265-data-truncated-for-column]
---
## What it means

When either operand of `-` is `UNSIGNED`, MySQL computes the result as `BIGINT UNSIGNED` by default. An unsigned type has no room for negative numbers, so whenever the result would be below zero, MySQL raises error 1690 instead of returning a value. The expression shown in the message tells you exactly which calculation failed.

```sql
SELECT CAST(3 AS UNSIGNED) - 5;
-- ERROR 1690 (22003): BIGINT UNSIGNED value is out of range in '(cast(3 as unsigned) - 5)'
```

It typically appears in queries like `stock - reserved`, `end_id - start_id` or `a.count - b.count` where the columns are `INT UNSIGNED`, and only for rows where the second value is larger, so it may work for months before failing.

## Fix 1: cast to SIGNED in the query

```sql
SELECT id, CAST(stock AS SIGNED) - CAST(reserved AS SIGNED) AS available
FROM products;
```

Negative results now come back as negative numbers. Casting one operand is not always enough, since the other is still unsigned; cast both to be safe.

## Fix 2: clamp the result to zero

If a negative value makes no sense (available stock can't be below 0), avoid computing it:

```sql
SELECT id,
       IF(stock > reserved, stock - reserved, 0) AS available
FROM products;

-- or
SELECT id, GREATEST(stock, reserved) - reserved AS available FROM products;
```

In `WHERE` clauses, rewrite the comparison so no subtraction is needed:

```sql
-- fails for rows where reserved > stock
WHERE stock - reserved > 0
-- safe
WHERE stock > reserved
```

## Fix 3: use the `NO_UNSIGNED_SUBTRACTION` SQL mode

With this mode, subtraction involving unsigned operands returns a **signed** result:

```sql
SET SESSION sql_mode = CONCAT(@@sql_mode, ',NO_UNSIGNED_SUBTRACTION');
```

To make it permanent, add it to `sql_mode` in `my.cnf` under `[mysqld]` (keep the modes already in use, check them with `SELECT @@GLOBAL.sql_mode;`). This changes behaviour for every query, so prefer the explicit `CAST` if only a few queries are affected.

## Fix 4: the column shouldn't be unsigned

If the value can legitimately go negative (balances, deltas, adjustments), change the column:

```sql
ALTER TABLE products MODIFY reserved INT NOT NULL DEFAULT 0;
```

Check for values above the signed maximum first (`INT` max is 2147483647, while `INT UNSIGNED` goes to 4294967295), or use `BIGINT`.

## The signed variant: `BIGINT value is out of range`

`ERROR 1690 ... BIGINT value is out of range` (without UNSIGNED) means a signed calculation overflowed, for example multiplying large IDs or summing very large counters. Use `DECIMAL` for the calculation:

```sql
SELECT CAST(big_a AS DECIMAL(30,0)) * big_b FROM t;
```

## ORMs

The error surfaces in Laravel, Django, Prisma and others as `SQLSTATE[22003]: Numeric value out of range: 1690`. Apply the same fixes in raw expressions (e.g. `DB::raw('CAST(stock AS SIGNED) - CAST(reserved AS SIGNED)')`) or migrate the column type.
