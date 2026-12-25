---
error: "ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded"
error_full: |
  ERROR 1524 (HY000): Plugin 'mysql_native_password' is not loaded
  SQLSTATE[HY000] [1524] Plugin 'mysql_native_password' is not loaded
cat: database
description: "MySQL 8.4 disables the old mysql_native_password authentication plugin by default and MySQL 9 removes it, so users created with it can no longer log in. Switch those accounts to caching_sha2_password, or re-enable the plugin on 8.4."
tldr: "Convert the account: `ALTER USER 'app'@'%' IDENTIFIED WITH caching_sha2_password BY 'password';`. On MySQL 8.4 you can instead re-enable the old plugin with `mysql_native_password=ON` under `[mysqld]` in my.cnf and restart. On MySQL 9.x the plugin no longer exists, so converting is the only option (or pin the Docker image to `mysql:8.0`)."
keywords: mysql error 1524 hy000 plugin mysql_native_password is not loaded mysql 8.4 9.0 caching_sha2_password alter user identified with authentication_policy docker mysql latest upgrade php laravel
related: [db-mysql-authentication-plugin-caching-sha2-password-cannot-be-loaded, db-mysql-access-denied-for-user-root-localhost, db-mysql-public-key-retrieval-is-not-allowed]
---
## What it means

MySQL accounts each have an authentication plugin. `mysql_native_password` was the default before MySQL 8.0 and many older guides still create users with it. Its status changed:

- **MySQL 8.0**: available, deprecated.
- **MySQL 8.4 LTS**: still shipped, but **disabled by default**.
- **MySQL 9.0 and later**: removed.

When an account (or your `ALTER USER ... IDENTIFIED WITH mysql_native_password` statement) needs a plugin that is not loaded, MySQL answers with error 1524. This typically appears right after upgrading, or after `docker pull mysql:latest` moved you to a newer major version.

MariaDB is not affected; it keeps `mysql_native_password`.

## Find the affected accounts

Log in with an account that still works (often `root` via the socket, `sudo mysql`):

```sql
SELECT user, host, plugin FROM mysql.user
WHERE plugin = 'mysql_native_password';
```

## Fix 1: switch the users to caching_sha2_password (recommended)

```sql
ALTER USER 'app'@'%' IDENTIFIED WITH caching_sha2_password BY 'S3cure-pass';
```

You must set the password again because the old hash cannot be converted. Then update the password in your application's config if you changed it.

Client libraries need `caching_sha2_password` support. Current versions of PHP mysqlnd, `mysql2` for Node, MySQL Connector/J, Connector/Python and PyMySQL support it. The old Node `mysql` package does not; switch to `mysql2`. If the client connects without TLS, it may also need RSA key exchange, see [Public Key Retrieval is not allowed](/database/db-mysql-public-key-retrieval-is-not-allowed/).

## Fix 2: re-enable the plugin on MySQL 8.4

As a short-term workaround on 8.4 only, add to `my.cnf` (`/etc/mysql/my.cnf`, `/etc/my.cnf` or a file under `conf.d/`):

```ini
[mysqld]
mysql_native_password=ON
```

```bash
sudo systemctl restart mysql      # or mysqld
```

With the official Docker image you can pass it as a server option:

```bash
docker run -d -e MYSQL_ROOT_PASSWORD=secret mysql:8.4 --mysql-native-password=ON
```

This does not work on 9.x, so plan the migration in Fix 1 anyway.

## Fix 3: pin the version you expect

If an unplanned upgrade broke things, pin the major version instead of `latest`:

```yaml
services:
  db:
    image: mysql:8.0
```

Do not downgrade a data directory that a newer major version already upgraded; restore from a dump (`mysqldump`) instead.

## Locked out completely (root uses native password)

If no account can log in, restart MySQL with `--skip-grant-tables` (connections are then unauthenticated; also add `--skip-networking` so only local clients can connect), then:

```sql
FLUSH PRIVILEGES;
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'NewRootPass';
```

Restart MySQL normally afterwards.

## Creating new users

Do not copy old tutorials that use `IDENTIFIED WITH mysql_native_password`. Use the default plugin:

```sql
CREATE USER 'app'@'%' IDENTIFIED BY 'S3cure-pass';
GRANT ALL PRIVILEGES ON appdb.* TO 'app'@'%';
```
