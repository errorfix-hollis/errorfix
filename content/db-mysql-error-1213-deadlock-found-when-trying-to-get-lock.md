---
error: "ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction"
error_full: |
  ERROR 1213 (40001): Deadlock found when trying to get lock; try restarting transaction
  ER_LOCK_DEADLOCK: Deadlock found when trying to get lock; try restarting transaction
cat: database
description: "Two transactions each held a row lock the other needed, so InnoDB rolled one of them back. Retry the whole transaction, then make deadlocks rarer by locking rows in a consistent order and indexing the WHERE columns."
tldr: "Catch error 1213 and run the whole transaction again from the start, not just the last statement. To find the cause, run `SHOW ENGINE INNODB STATUS` and read `LATEST DETECTED DEADLOCK`. Then update rows in the same order everywhere and index the columns in your WHERE clauses."
keywords: mysql error 1213 40001 deadlock found when trying to get lock try restarting transaction innodb er_lock_deadlock retry show engine innodb status
related: [db-mysql-error-1205-lock-wait-timeout-exceeded, db-postgres-deadlock-detected, db-sqlite-database-is-locked]
---
## What it means

Transaction A holds a lock that B wants, and B holds one that A wants. Neither can continue, so InnoDB picks a victim, rolls back its **entire** transaction and returns error 1213. The other one carries on.

A simple way to get there:

| Session 1 | Session 2 |
|---|---|
| `UPDATE accounts ... WHERE id = 1` | |
| | `UPDATE accounts ... WHERE id = 2` |
| `UPDATE accounts ... WHERE id = 2` (waits) | |
| | `UPDATE accounts ... WHERE id = 1` (error 1213) |

An occasional deadlock is normal in a busy database, and your code should handle it.

## Fix 1: retry the whole transaction

Earlier statements in the transaction were undone too, so rerunning only the failed one would lose data. An example for Node with mysql2:

```js
async function withRetry(pool, work, attempts = 3) {
  for (let i = 1; ; i++) {
    const conn = await pool.getConnection();
    try {
      await conn.beginTransaction();
      const result = await work(conn);
      await conn.commit();
      return result;
    } catch (err) {
      await conn.rollback();
      if (err.code !== 'ER_LOCK_DEADLOCK' || i >= attempts) throw err;
      await new Promise(r => setTimeout(r, 50 * i + Math.random() * 50));
    } finally {
      conn.release();
    }
  }
}
```

In other languages, check for error number `1213`. Keep emails, API calls and other side effects outside the retried function.

## Fix 2: find the two statements

```sql
SHOW ENGINE INNODB STATUS\G
```

Look for `LATEST DETECTED DEADLOCK`. For both transactions it shows the last statement, the locks held (`HOLDS THE LOCK(S)`), the lock it was waiting for and which one was rolled back. The table and index are named in each `RECORD LOCKS` line.

Only the most recent deadlock is kept there. To write all of them to the MySQL error log:

```sql
SET GLOBAL innodb_print_all_deadlocks = ON;
```

## Fix 3: lock rows in the same order

If every transaction touches rows in the same order, the cycle above can't form. For a transfer between two accounts, lock both first, sorted by id:

```sql
START TRANSACTION;
SELECT id, balance FROM accounts WHERE id IN (1, 2) ORDER BY id FOR UPDATE;
UPDATE accounts SET balance = balance - 10 WHERE id = 2;
UPDATE accounts SET balance = balance + 10 WHERE id = 1;
COMMIT;
```

Do the same in batch jobs: sort the ids before updating. If you use several tables, touch them in the same order everywhere.

## Fix 4: index the WHERE columns

At the default isolation level (`REPEATABLE READ`), an `UPDATE` or `DELETE` that can't use an index locks every row it scans, not only the matching ones. Check it:

```sql
EXPLAIN UPDATE orders SET status = 'sent' WHERE customer_id = 42;
```

If `key` is `PRIMARY` and `rows` is close to the table size, it's scanning the whole table. Add an index:

```sql
CREATE INDEX idx_orders_customer ON orders (customer_id);
```

## Fix 5: keep transactions short

Locks are held until commit or rollback. Do slow work such as HTTP requests before `START TRANSACTION`, and split huge updates into smaller batches that commit separately.

## Is it 1213 or 1205?

Error 1205 (`Lock wait timeout exceeded`) means a transaction waited too long for a lock, usually because another one stayed open. There's no cycle, so look for the long-running transaction instead.
