---
error: "ERROR 1146 (42S02): Table 'db.table' doesn't exist"
error_full: |
  ERROR 1146 (42S02): Table 'shop.users' doesn't exist
  SQLSTATE[42S02]: Base table or view not found: 1146 Table 'shop.users' doesn't exist
  java.sql.SQLSyntaxErrorException: Table 'shop.users' doesn't exist
cat: database
description: "MySQL cannot find the table in the database it is querying. Usually the wrong database is selected, migrations were never run, or the table name's letter case does not match on a case-sensitive server."
tldr: "Run `SELECT DATABASE();` and `SHOW TABLES;` to see what actually exists. Connect to the right database, run your migrations (`php artisan migrate`, `python manage.py migrate`, etc.), and match the table name's exact case on Linux servers."
keywords: mysql error 1146 42S02 table doesn't exist base table or view not found laravel django hibernate lower_case_table_names case sensitive migration mariadb
related: [db-mysql-error-1049-unknown-database, db-mysql-error-1046-no-database-selected, db-postgres-relation-does-not-exist]
---
## What it means

The message shows `database.table`: MySQL looked for that exact table in that exact database and found nothing. The database exists (otherwise you'd get [error 1049](/database/db-mysql-error-1049-unknown-database/)), but the table does not, at least not under that name.

First, check what MySQL sees:

```sql
SELECT DATABASE();
SHOW TABLES;
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_name LIKE '%user%';
```

The last query searches all databases, so it tells you if the table lives somewhere else or has a different spelling.

## Cause 1: connected to the wrong database

The app's config points to a different database than the one you created the table in (common with `.env` vs `.env.local`, test databases, or Docker containers with their own data). Fix the database name in the connection settings, or qualify the table:

```sql
SELECT * FROM shop.users;
```

## Cause 2: migrations were never run

On a fresh database (new environment, CI, a new Docker volume), the schema is empty until migrations run:

```bash
php artisan migrate            # Laravel
python manage.py migrate       # Django
npx prisma migrate deploy      # Prisma
npx sequelize-cli db:migrate   # Sequelize
```

For Spring/Hibernate, either run your Flyway/Liquibase migrations or (for development only) set `spring.jpa.hibernate.ddl-auto=update`.

In Django, the table name is `<app>_<model>` (e.g. `shop_order`); if you added a model without `makemigrations`, the table never gets created:

```bash
python manage.py makemigrations shop
python manage.py migrate
```

## Cause 3: letter case on Linux

On Linux, MySQL table names are case-sensitive by default (`lower_case_table_names=0`), because tables map to files. `Users` and `users` are different tables. Code developed on Windows or macOS (case-insensitive) breaks when deployed to Linux.

Fix: use the exact case everywhere. In JPA, set the name explicitly:

```java
@Entity
@Table(name = "users")
public class User { ... }
```

Changing `lower_case_table_names` is not a quick fix: on MySQL 8.0 it can only be set when the data directory is initialized.

## Cause 4: the table was dropped, renamed or is a view that broke

Check your migration history or binlogs for `DROP TABLE` / `RENAME TABLE`. If a **view** references a table that no longer exists, querying the view gives a similar error; `SHOW CREATE VIEW viewname;` shows what it depends on.

## Cause 5: table files copied without InnoDB data

If you restored a database by copying files from a data directory (instead of `mysqldump`), `SHOW TABLES` may list the table but queries return 1146, because InnoDB's data dictionary does not know about it. Restore from a proper dump instead:

```bash
mysqldump -u root -p shop > shop.sql      # on the source
mysql -u root -p shop < shop.sql          # on the target
```

Also check the MySQL error log for InnoDB messages about the table.
