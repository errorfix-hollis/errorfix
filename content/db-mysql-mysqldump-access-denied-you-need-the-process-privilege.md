---
error: "mysqldump: Error: 'Access denied; you need (at least one of) the PROCESS privilege(s) for this operation' when trying to dump tablespaces"
error_full: |
  mysqldump: Error: 'Access denied; you need (at least one of) the PROCESS privilege(s) for this operation' when trying to dump tablespaces
cat: database
description: "Newer mysqldump versions query INFORMATION_SCHEMA.FILES to dump tablespace info, which requires the global PROCESS privilege. Your backup user doesn't have it."
tldr: "If you don't use custom tablespaces (most people don't), add `--no-tablespaces`: `mysqldump --no-tablespaces -u backup -p mydb > mydb.sql`. Or grant the privilege as an admin: `GRANT PROCESS ON *.* TO 'backup'@'localhost';` (PROCESS is global, so it must be `*.*`)."
keywords: mysqldump access denied you need at least one of the process privilege for this operation when trying to dump tablespaces no-tablespaces grant process mysql 8 backup user cpanel
related: [db-mysql-error-1044-access-denied-for-user-to-database, db-mysql-access-denied-for-user-root-localhost, db-mysql-error-1290-secure-file-priv]
---
## What it means

By default mysqldump dumps tablespace definitions (`CREATE LOGFILE GROUP` / `CREATE TABLESPACE`) by reading `INFORMATION_SCHEMA.FILES`. Since the MySQL 8.0.21 and 5.7.31 releases, reading that table requires the **PROCESS** privilege. A backup user that only has `SELECT`, `LOCK TABLES`, `SHOW VIEW` etc. on one database doesn't have it, so mysqldump prints this error.

Tablespace definitions only matter if you created general tablespaces or use NDB Cluster disk data. For normal InnoDB databases there is nothing to dump there.

## Fix 1: skip tablespaces (no admin access needed)

```bash
mysqldump --no-tablespaces -u backup -p mydb > mydb.sql
```

Or put it in the user's option file so cron jobs and tools pick it up automatically (`~/.my.cnf`):

```ini
[mysqldump]
no-tablespaces
```

`--no-tablespaces` only skips tablespace statements; tables, data, views and triggers are still dumped normally.

## Fix 2: grant PROCESS to the backup user

If you can log in as an admin and are OK with the user seeing other sessions' queries (that's what PROCESS also allows, via `SHOW PROCESSLIST`):

```sql
GRANT PROCESS ON *.* TO 'backup'@'localhost';
```

PROCESS is a **global** privilege. Granting it on one database fails:

```sql
GRANT PROCESS ON mydb.* TO 'backup'@'localhost';
-- ERROR 1221 (HY000): Incorrect usage of DB GRANT and GLOBAL PRIVILEGES
```

Check what the user has:

```sql
SHOW GRANTS FOR 'backup'@'localhost';
```

## Managed hosting / cloud databases

On shared hosting (cPanel) or some managed services you can't grant global privileges. Use `--no-tablespaces`. GUI tools that call mysqldump (MySQL Workbench, phpMyAdmin exports via CLI, backup plugins) often have an "extra options" field where you can add it.

## Other privilege errors from mysqldump

The same backup user may hit related errors; these need different privileges:

| Message mentions | Fix |
|---|---|
| `when using LOCK TABLES` | `GRANT LOCK TABLES ON mydb.*`, or use `--single-transaction` for InnoDB |
| `SHOW VIEW` | `GRANT SHOW VIEW ON mydb.*` |
| `TRIGGER` | `GRANT TRIGGER ON mydb.*` |
| `RELOAD` / `FLUSH` (with `--master-data`/`--source-data` or `--flush-logs`) | `GRANT RELOAD ON *.*` or drop those options |

A typical least-privilege InnoDB backup command:

```bash
mysqldump --single-transaction --no-tablespaces --routines --triggers \
  -u backup -p mydb > mydb.sql
```

