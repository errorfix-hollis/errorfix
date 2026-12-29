---
error: "ERROR: cannot truncate a table referenced in a foreign key constraint"
error_full: |
  ERROR:  cannot truncate a table referenced in a foreign key constraint
  DETAIL:  Table "orders" references "customers".
  HINT:  Truncate table "orders" at the same time, or use TRUNCATE ... CASCADE.
cat: database
description: "PostgreSQL won't truncate a table that another table's foreign key points to, even if that other table is empty. Truncate both tables in one statement, or use DELETE to keep the other table's rows."
tldr: "Truncate the tables together: `TRUNCATE customers, orders;`. `TRUNCATE customers CASCADE;` also works, but it empties every table that references it, directly or indirectly. To keep the other tables, use `DELETE FROM customers;` instead."
keywords: postgres postgresql cannot truncate a table referenced in a foreign key constraint truncate cascade restart identity delete empty table 0A000
related: [db-postgres-violates-foreign-key-constraint, db-mysql-error-1451-cannot-delete-or-update-a-parent-row, db-postgres-relation-does-not-exist]
---
## What it means

`TRUNCATE` empties a table without looking at individual rows, so PostgreSQL can't check whether other rows still point to it. It refuses based on the constraint alone. That's why you get the error even when the referencing table is empty, and why truncating the child first in a separate statement doesn't help:

```sql
TRUNCATE orders;
TRUNCATE customers;   -- still fails
```

## Fix 1: truncate both tables in one statement

```sql
TRUNCATE customers, orders;
```

This is the safest form, because you name every table that will be emptied. If another table is involved, you get an error instead of a surprise.

To reset the id sequences as well:

```sql
TRUNCATE customers, orders RESTART IDENTITY;
```

## Fix 2: CASCADE, after checking what it empties

```sql
TRUNCATE customers CASCADE;
```

This **deletes all rows in every table that references `customers`**, and in the tables that reference those. It isn't the same as `ON DELETE CASCADE`: even a key defined as `ON DELETE SET NULL` gets its whole table emptied.

List the tables that point directly to `customers`:

```sql
SELECT conrelid::regclass AS table_name, conname
FROM pg_constraint
WHERE confrelid = 'customers'::regclass AND contype = 'f';
```

Or try it in a transaction. PostgreSQL can roll back a `TRUNCATE`, and it prints a notice for each extra table:

```sql
BEGIN;
TRUNCATE customers CASCADE;
-- NOTICE:  truncate cascades to table "orders"
ROLLBACK;
```

Replace `ROLLBACK` with `COMMIT` once the list is what you expect.

## Fix 3: use DELETE to keep the other tables

`DELETE` checks rows one by one, so it works when nothing references them, and it follows the key's `ON DELETE` rule:

```sql
DELETE FROM customers;
```

It's slower on big tables and doesn't reset the sequence. Do that separately:

```sql
ALTER SEQUENCE customers_id_seq RESTART WITH 1;
```

If rows still reference the table, you'll get a foreign key violation instead. Delete or update those rows first.

## Fix 4: reload a parent table and keep its children

If you want to replace the contents of `customers` while keeping `orders`, drop the constraint and add it back in one transaction:

```sql
BEGIN;
ALTER TABLE orders DROP CONSTRAINT orders_customer_id_fkey;
TRUNCATE customers;
-- load the new customers here
ALTER TABLE orders ADD CONSTRAINT orders_customer_id_fkey
  FOREIGN KEY (customer_id) REFERENCES customers (id);
COMMIT;
```

Adding the constraint checks all existing orders. If one points to a missing customer, that step fails and you can roll everything back. Copy the original definition first, including any `ON DELETE` clause; `\d orders` in psql shows it.

## What doesn't work

Disabling triggers doesn't get around this check. We tried both of these on PostgreSQL 16 and the `TRUNCATE` still failed:

```sql
SET session_replication_role = replica;
ALTER TABLE customers DISABLE TRIGGER ALL;
```
