---
error: "Authentication plugin 'caching_sha2_password' cannot be loaded"
error_full: |
  ERROR 2059 (HY000): Authentication plugin 'caching_sha2_password' cannot be loaded: /usr/lib/mysql/plugin/caching_sha2_password.so: cannot open shared object file: No such file or directory
cat: database
description: "The MySQL server (8.0+) asks the client to log in with the `caching_sha2_password` plugin, but your client or driver is too old to support it. The fix is to upgrade the client, or switch that one account to an auth plugin the old client understands."
tldr: "Upgrade the client/driver (MySQL 8 client, current MySQL Workbench/DBeaver, `mysql2` instead of `mysql` in Node, recent PHP/mysqlnd, Connector/J 8+). If you can't, change the user on the server: `ALTER USER 'app'@'%' IDENTIFIED WITH mysql_native_password BY 'password';` (works on 8.0; disabled by default in 8.4 and removed in 9.x)."
keywords: mysql authentication plugin caching_sha2_password cannot be loaded error 2059 er_not_supported_auth_mode client does not support authentication protocol mysql_native_password mysql 8 workbench navicat php node mysql2
related: [db-mysql-public-key-retrieval-is-not-allowed, db-mysql-access-denied-for-user-root-localhost, db-mysql-error-2003-cant-connect-to-mysql-server]
---
## What it means

MySQL 8.0 changed the default authentication plugin for new users from `mysql_native_password` to `caching_sha2_password`. When you connect, the server tells the client which plugin to use. A client library built before MySQL 8 (MySQL 5.7 clients, old MariaDB client libraries, old GUI tools, old language drivers) doesn't have that plugin and tries to load it from disk as a shared library — which isn't there, hence the `cannot open shared object file` part.

Related symptoms of the same mismatch:

- Node.js `mysql` package: `ER_NOT_SUPPORTED_AUTH_MODE: Client does not support authentication protocol requested by server; consider upgrading MySQL client`
- PHP: `The server requested authentication method unknown to the client [caching_sha2_password]`

Check which plugin the account uses:

```sql
SELECT user, host, plugin FROM mysql.user WHERE user = 'app';
```

## Fix 1: upgrade the client or driver (preferred)

`caching_sha2_password` is the current default and the more secure option, so the long-term fix is a client that supports it:

- **Command line:** install the MySQL 8 client (`mysql --version` should show 8.x). Some MariaDB-based `mysql` clients can't do it; use the Oracle MySQL client.
- **Node.js:** replace `mysql` with `mysql2` (`npm i mysql2`). Its API is largely compatible: `require('mysql2')` or `require('mysql2/promise')`.
- **PHP:** use a current PHP with mysqlnd; very old PHP 7.x releases lack support.
- **Java:** use MySQL Connector/J 8.x or newer (`com.mysql:mysql-connector-j`).
- **Python:** `mysql-connector-python` and `PyMySQL` support it in current versions; PyMySQL needs the `cryptography` package for the full handshake without TLS.
- **GUI tools:** update MySQL Workbench, DBeaver, Navicat, HeidiSQL to a current release.

## Fix 2: switch the account to `mysql_native_password`

If you're stuck with an old client, change only the affected account on MySQL 8.0:

```sql
ALTER USER 'app'@'%' IDENTIFIED WITH mysql_native_password BY 'a-strong-password';
FLUSH PRIVILEGES;
```

Match `user@host` exactly as listed in `mysql.user` (`'root'@'localhost'` is different from `'root'@'%'`).

Be aware: `mysql_native_password` is deprecated. In MySQL 8.4 it is disabled by default and in 9.x it was removed, so this is a stopgap, not a fix. On those versions, upgrade the client.

## Fix 3: Docker images

The `mysql:latest` tag now points to 9.x, where the native-password workaround is gone. If a legacy app needs it, pin an 8.0 image (`mysql:8.0`) while you upgrade the client side — and don't rely on `latest` for databases at all.

## Afterwards: "Public Key Retrieval is not allowed"

With `caching_sha2_password` and SSL disabled, some drivers (notably Connector/J) then fail with *Public Key Retrieval is not allowed*. That's the next step of the same handshake; see the related page.
