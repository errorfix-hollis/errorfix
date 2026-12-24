---
error: "ERROR 1698 (28000): Access denied for user 'root'@'localhost'"
error_full: |
  $ mysql -u root -p
  Enter password:
  ERROR 1698 (28000): Access denied for user 'root'@'localhost'
cat: database
description: "On Ubuntu/Debian, MySQL and MariaDB's root user authenticates through the Unix socket (auth_socket / unix_socket plugin), not a password, so only the system root user can log in as it. Use `sudo mysql`, or create a separate password user for your apps."
tldr: "Log in with `sudo mysql` (no password). Then create an app user: `CREATE USER 'app'@'localhost' IDENTIFIED BY 'StrongPass!1'; GRANT ALL PRIVILEGES ON mydb.* TO 'app'@'localhost';`. Only if you really need password login as root: `ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'StrongPass!1';` (MySQL 8)."
keywords: mysql error 1698 28000 access denied for user root localhost auth_socket unix_socket sudo mysql ubuntu debian mariadb phpmyadmin create user grant alter user caching_sha2_password
related: [db-mysql-access-denied-for-user-root-localhost, db-mysql-error-1819-your-password-does-not-satisfy-the-current-policy-requirements, db-mysql-authentication-plugin-caching-sha2-password-cannot-be-loaded]
---
## What it means

Error **1698** (unlike 1045, "using password: YES/NO") almost always means the account uses **socket authentication**: the server checks which operating-system user is connecting through the Unix socket, and ignores passwords. Ubuntu and Debian packages set up `root@localhost` this way for MySQL (`auth_socket`) and MariaDB (`unix_socket`).

So `mysql -u root -p` run as your normal Linux user fails no matter what password you type, and so do apps and phpMyAdmin connecting as root.

Confirm:

```bash
sudo mysql -e "SELECT user, host, plugin FROM mysql.user;"
```

`auth_socket` or `unix_socket` in the plugin column for root confirms it.

## Fix 1: log in the intended way

```bash
sudo mysql
```

No `-u root -p` needed. This is the right way to administer the server on these distributions.

## Fix 2 (recommended): create a separate user for apps

Don't point applications at root. Inside `sudo mysql`:

```sql
CREATE DATABASE IF NOT EXISTS mydb;
CREATE USER 'app'@'localhost' IDENTIFIED BY 'StrongPass!1';
GRANT ALL PRIVILEGES ON mydb.* TO 'app'@'localhost';
```

Then connect with `mysql -u app -p mydb`. For phpMyAdmin or a tool that needs full access, create an admin user instead:

```sql
CREATE USER 'admin'@'localhost' IDENTIFIED BY 'StrongPass!1';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;
```

If `CREATE USER` fails with error 1819, the password doesn't meet the `validate_password` policy; choose a longer one with mixed characters.

## Fix 3: switch root to password authentication

Only if something really must log in as root with a password.

MySQL 8.x:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'StrongPass!1';
```

Older clients/connectors that don't support `caching_sha2_password` fail with a different error; see the related page. After this change `sudo mysql` alone no longer works; use `mysql -u root -p`.

MariaDB 10.4+ can allow both socket and password login:

```sql
ALTER USER root@localhost IDENTIFIED VIA unix_socket OR mysql_native_password USING PASSWORD('StrongPass!1');
```

## Fix 4: you're already in sudo and it still fails

- You connect over TCP (`-h 127.0.0.1`) instead of the socket: socket auth needs the socket. Use `sudo mysql` without `-h`, or `-h localhost`.
- Root was changed to password auth earlier and the password is unknown: you need a root password reset (start the server with `--skip-grant-tables`, see the related 1045 page).

## Same error for a non-root user

If a user created with `IDENTIFIED WITH auth_socket` gets 1698, the Linux user name must equal the MySQL user name. Either log in as that Linux user, or give the account a password with `ALTER USER ... IDENTIFIED BY ...`.
