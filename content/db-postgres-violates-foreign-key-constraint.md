---
error: "ERROR: insert or update on table violates foreign key constraint"
error_full: |
  ERROR:  insert or update on table "orders" violates foreign key constraint "orders_customer_id_fkey"
  DETAIL:  Key (customer_id)=(42) is not present in table "customers".
  ERROR:  update or delete on table "customers" violates foreign key constraint "orders_customer_id_fkey" on table "orders"
  DETAIL:  Key (id)=(1) is still referenced from table "orders".
cat: database
description: "PostgreSQL blocked a change that would leave a row pointing to a parent that doesn't exist. Insert the parent row first, or when deleting, remove the child rows first or use ON DELETE CASCADE."
tldr: "Read the DETAIL line. `is not present in table`: insert the parent row first, or correct the id. `is still referenced from table`: delete or update the child rows first, or recreate the constraint with `ON DELETE CASCADE` or `ON DELETE SET NULL`."
keywords: postgres postgresql insert or update on table violates foreign key constraint key is not present in table still referenced from table 23503 on delete cascade deferrable not valid
related: [db-postgres-duplicate-key-value-violates-unique-constraint, db-postgres-null-value-in-column-violates-not-null-constraint, db-mysql-error-1452-cannot-add-or-update-a-child-row]
---
## What it means

A foreign key says that every `orders.customer_id` must exist in `customers.id`. The two versions of the message are the two ways to break that rule:

- **insert or update on table "orders"**: the child row points to a parent that isn't there.
- **update or delete on table "customers"**: you're removing a parent that children still use.

The DETAIL line names the column and value. To see the constraint itself, run `\d orders` in psql, or:

```sql
SELECT conname, conrelid::regclass, confrelid::regclass, pg_get_constraintdef(oid)
FROM pg_constraint
WHERE contype = 'f';
```

## Cause 1: the parent row doesn't exist yet

Insert the parent first and use the id it returns, rather than a hard-coded one:

```sql
WITH c AS (
  INSERT INTO customers (name) VALUES ('Ada') RETURNING id
)
INSERT INTO orders (customer_id) SELECT id FROM c;
```

In application code, also check that both statements use the same transaction. A parent inserted in another connection isn't visible until it's committed.

## Cause 2: a placeholder such as 0 instead of NULL

Forms and ORMs sometimes send `0` or a default id for "none". `0` is a value and must exist in the parent table. `NULL` skips the check, provided the column allows it:

```sql
INSERT INTO orders (customer_id) VALUES (NULL);
```

## Cause 3: deleting a parent that has children

Decide what should happen to the children. Delete them yourself:

```sql
BEGIN;
DELETE FROM orders WHERE customer_id = 1;
DELETE FROM customers WHERE id = 1;
COMMIT;
```

Or let the database do it from now on:

```sql
ALTER TABLE orders
  DROP CONSTRAINT orders_customer_id_fkey,
  ADD CONSTRAINT orders_customer_id_fkey
    FOREIGN KEY (customer_id) REFERENCES customers(id) ON DELETE CASCADE;
```

`CASCADE` silently deletes the child rows, so use it only when they're meaningless without the parent. `ON DELETE SET NULL` keeps them and clears the reference.

## Cause 4: adding the constraint to existing data

`ALTER TABLE ... ADD CONSTRAINT` fails with the same message if old rows are already orphaned. Find them:

```sql
SELECT o.*
FROM orders o
LEFT JOIN customers c ON c.id = o.customer_id
WHERE o.customer_id IS NOT NULL AND c.id IS NULL;
```

Fix or delete those rows, then add the constraint. To protect new rows right away and clean up later:

```sql
ALTER TABLE orders ADD CONSTRAINT orders_customer_id_fkey
  FOREIGN KEY (customer_id) REFERENCES customers(id) NOT VALID;
-- after the cleanup
ALTER TABLE orders VALIDATE CONSTRAINT orders_customer_id_fkey;
```

## Cause 5: bulk loads in the wrong order

Load parent tables before child tables. If tables reference each other, make the constraint deferrable so it's checked at `COMMIT`:

```sql
ALTER TABLE orders ALTER CONSTRAINT orders_customer_id_fkey
  DEFERRABLE INITIALLY DEFERRED;
```

Rows may then be inserted in any order inside one transaction. If a parent is still missing at the end, `COMMIT` fails with this same error.
