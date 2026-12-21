---
error: "ERROR 1819 (HY000): Your password does not satisfy the current policy requirements"
error_full: |
  ERROR 1819 (HY000): Your password does not satisfy the current policy requirements
cat: database
description: "The MySQL `validate_password` component (or plugin) is enabled and the password in your `CREATE USER`, `ALTER USER` or `SET PASSWORD` is too short or too simple for the configured policy."
tldr: "Check the rules with `SHOW VARIABLES LIKE 'validate_password%';` and use a password that meets them (default MEDIUM: at least 8 characters with upper case, lower case, a digit and a special character). For a local dev box you can relax it: `SET GLOBAL validate_password.policy = LOW;` (MySQL 8; `validate_password_policy` on 5.7)."
keywords: mysql error 1819 hy000 your password does not satisfy the current policy requirements validate_password policy length low medium strong create user alter user mysql_secure_installation ubuntu
related: [db-mysql-access-denied-for-user-root-localhost, db-mysql-authentication-plugin-caching-sha2-password-cannot-be-loaded, db-mysql-error-1130-host-is-not-allowed-to-connect]
---
## What it means

MySQL's password validation checks every new password. Running `mysql_secure_installation` and answering "yes" to *VALIDATE PASSWORD* enables it, and some packages enable it by default. With the default `MEDIUM` policy a password needs:

- at least `validate_password.length` characters (default 8),
- at least one upper-case and one lower-case letter,
- at least one digit,
- at least one special (non-alphanumeric) character.

`LOW` checks only the length; `STRONG` additionally rejects passwords that match words in a dictionary file.

## Step 1: see the active policy

```sql
SHOW VARIABLES LIKE 'validate_password%';
```

MySQL 8.0+ uses the *component* with dotted names (`validate_password.policy`, `validate_password.length`). MySQL 5.7 uses the *plugin* with underscores (`validate_password_policy`, `validate_password_length`). If the query returns nothing, validation isn't active and the error came from somewhere else.

You can test a candidate password:

```sql
SELECT VALIDATE_PASSWORD_STRENGTH('MyS3cret!pass');   -- 0..100; policy MEDIUM needs 75
```

## Fix 1: use a compliant password (recommended)

```sql
CREATE USER 'app'@'localhost' IDENTIFIED BY 'Tr0ub4dor&3-Horse';
ALTER USER 'root'@'localhost' IDENTIFIED BY 'N3w-Strong#Pass';
```

Generate one with `openssl rand -base64 18` and add a symbol and digit if needed. Avoid the username inside the password: the check rejects that too (controlled by `validate_password.check_user_name`, ON by default).

## Fix 2: relax the policy (development machines)

MySQL 8:

```sql
SET GLOBAL validate_password.policy = LOW;
SET GLOBAL validate_password.length = 6;
```

MySQL 5.7:

```sql
SET GLOBAL validate_password_policy = LOW;
SET GLOBAL validate_password_length = 6;
```

`SET GLOBAL` is lost on restart. On MySQL 8 use `SET PERSIST` instead to keep it, or add to the `[mysqld]` section of `my.cnf`:

```ini
[mysqld]
validate_password.policy = LOW
```

## Fix 3: remove validation entirely (dev only)

MySQL 8 component:

```sql
UNINSTALL COMPONENT 'file://component_validate_password';
```

MySQL 5.7 plugin:

```sql
UNINSTALL PLUGIN validate_password;
```

Don't do this on a server reachable from a network.

## Ubuntu: stuck in mysql_secure_installation

On Ubuntu, `root` authenticates with `auth_socket`, and `mysql_secure_installation` may loop with this error or with "SET PASSWORD has no significance for user root". Log in as the system root and set the password and plugin yourself:

```bash
sudo mysql
```

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'N3w-Strong#Pass';
FLUSH PRIVILEGES;
```

Then run `mysql_secure_installation` again. If your client is old and can't use `caching_sha2_password`, see [authentication plugin caching_sha2_password cannot be loaded](/database/db-mysql-authentication-plugin-caching-sha2-password-cannot-be-loaded/).
