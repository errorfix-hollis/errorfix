---
error: "ERROR 1044 (42000): Access denied for user 'user'@'localhost' to database 'db'"
error_full: |
  ERROR 1044 (42000): Access denied for user 'app'@'localhost' to database 'shop'
  mysqldump: Got error: 1044: Access denied for user 'app'@'localhost' to database 'shop' when using LOCK TABLES
cat: database
description: "The login worked, but the MySQL account has no privileges on that database (or lacks a specific privilege like LOCK TABLES or CREATE). Grant the privileges as an admin user."
tldr: "As root, run `GRANT ALL PRIVILEGES ON shop.* TO 'app'@'localhost';` (or just the privileges needed). Check with `SHOW GRANTS FOR 'app'@'localhost';` and `SELECT USER(), CURRENT_USER();`. For mysqldump's LOCK TABLES variant, use `mysqldump --single-transaction` (InnoDB) or grant `LOCK TABLES`."
keywords: mysql error 1044 42000 access denied for user to database grant all privileges show grants current_user mysqldump when using lock tables single-transaction create database mariadb anonymous user
related: [db-mysql-access-denied-for-user-root-localhost, db-mysql-error-1049-unknown-database, db-mysql-error-1130-host-is-not-allowed-to-connect]
---
## What it means

Error 1044 is different from 1045. **1045** means the login itself failed (wrong password/user). **1044** means you are logged in, but the account MySQL matched you to has no rights on the named database for what you tried (USE, CREATE DATABASE, LOCK TABLES...).

Start by checking which account you really are:

```sql
SELECT USER(), CURRENT_USER();
SHOW GRANTS;
```

`USER()` is what you asked for; `CURRENT_USER()` is the account row MySQL actually used. Privileges come from `CURRENT_USER()`.

## Cause 1: no privileges were granted on the database

Creating a user doesn't give it access to anything. Log in as an admin and grant:

```sql
-- all privileges on one database
GRANT ALL PRIVILEGES ON shop.* TO 'app'@'localhost';

-- or only what an application needs
GRANT SELECT, INSERT, UPDATE, DELETE ON shop.* TO 'app'@'localhost';
```

On MySQL 8 the user must exist first (`CREATE USER 'app'@'localhost' IDENTIFIED BY '...';`); `GRANT ... IDENTIFIED BY` no longer works there. `FLUSH PRIVILEGES` is not needed after `GRANT`.

Make sure the host part matches how you connect: `'app'@'localhost'` and `'app'@'%'` are separate accounts with separate grants. If you connect over TCP from another machine or a Docker container, the `'%'` (or specific IP) account is used.

## Cause 2: the anonymous user is matched instead

Older installs and MariaDB can have an anonymous account `''@'localhost'`. Because it's more specific on host than `'app'@'%'`, a local login as `app` can be matched to it, and it has almost no privileges. `CURRENT_USER()` shows `@localhost` with an empty name.

```sql
SELECT user, host FROM mysql.user WHERE user = '';
DROP USER ''@'localhost';
```

Or create a matching `'app'@'localhost'` account with its own grants. `mysql_secure_installation` also removes anonymous users.

## Cause 3: CREATE DATABASE without global privileges

`CREATE DATABASE shop2;` needs `CREATE` on `*.*` or on that name pattern. A user granted only `shop.*` gets 1044 for any other database name. Either create it as root and grant access, or:

```sql
GRANT ALL PRIVILEGES ON `shop\_%`.* TO 'app'@'localhost';
```

(Backticks are required for the wildcard name; `\_` matches a literal underscore.)

On shared hosting (cPanel and similar) you usually can't create databases with SQL at all. Create them in the control panel; the name typically gets your account prefix, e.g. `myuser_shop`.

## Cause 4: mysqldump "when using LOCK TABLES"

By default mysqldump locks each table, which needs the `LOCK TABLES` privilege. For InnoDB tables, take a consistent dump without locks:

```bash
mysqldump --single-transaction -u app -p shop > shop.sql
```

Or grant the privilege:

```sql
GRANT LOCK TABLES ON shop.* TO 'app'@'localhost';
```

On MySQL 8.0.21+ mysqldump may then fail with an error saying you need the `PROCESS` privilege "when trying to dump tablespaces"; add `--no-tablespaces` (or grant `PROCESS ON *.*`).

## Cause 5: wrong database name

If the name in your connection string has a typo or wrong case (on Linux database names are case-sensitive), a user with only `shop.*` rights gets 1044 for the unknown name rather than 1049. Run `SHOW DATABASES;` to see the names you can access.
