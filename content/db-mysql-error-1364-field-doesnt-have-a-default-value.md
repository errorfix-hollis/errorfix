---
error: "ERROR 1364 (HY000): Field doesn't have a default value"
error_full: |
  ERROR 1364 (HY000): Field 'status' doesn't have a default value
  ERROR 1364 (HY000): Field 'id' doesn't have a default value
  SQLSTATE[HY000]: General error: 1364 Field 'status' doesn't have a default value
cat: database
description: "Your INSERT leaves out a NOT NULL column that has no default, and MySQL's strict mode refuses to guess a value. Supply the value, or give the column a default (AUTO_INCREMENT for an id)."
tldr: "Include the column in the INSERT, or give it a default: `ALTER TABLE users ALTER COLUMN status SET DEFAULT 'active';`. If the field is `id`, it's missing auto-increment: `ALTER TABLE users MODIFY id INT NOT NULL AUTO_INCREMENT;`. Don't turn off strict mode; it only hides missing data."
keywords: mysql error 1364 hy000 field doesn't have a default value strict_trans_tables sql_mode not null auto_increment id laravel fillable insert
related: [db-mysql-error-1366-incorrect-string-value, db-mysql-error-1265-data-truncated-for-column]
---
## What it means

The column named in the error is `NOT NULL`, has no `DEFAULT`, and isn't in your `INSERT`. With strict SQL mode, which is on by default in MySQL 8, the insert is rejected.

```sql
CREATE TABLE users (
  id INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
  email VARCHAR(255) NOT NULL,
  status VARCHAR(20) NOT NULL
);

INSERT INTO users (email) VALUES ('a@example.com');
-- ERROR 1364 (HY000): Field 'status' doesn't have a default value
```

List every column of a table that must be supplied:

```sql
SELECT column_name
FROM information_schema.columns
WHERE table_schema = DATABASE() AND table_name = 'users'
  AND is_nullable = 'NO' AND column_default IS NULL
  AND extra NOT LIKE '%auto_increment%';
```

## Fix 1: supply the value

If the value is really required, the query is what's wrong:

```sql
INSERT INTO users (email, status) VALUES ('a@example.com', 'active');
```

## Fix 2: give the column a default

```sql
ALTER TABLE users ALTER COLUMN status SET DEFAULT 'active';
```

For a creation time:

```sql
ALTER TABLE users
  ADD COLUMN created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP;
```

`TEXT`, `BLOB` and `JSON` columns don't accept a plain literal default (error 1101). In MySQL 8, write it as an expression, in parentheses:

```sql
ALTER TABLE users MODIFY bio TEXT NOT NULL DEFAULT ('');
```

## Fix 3: allow NULL

If "unknown" is a valid state, let the column be empty:

```sql
ALTER TABLE users MODIFY bio TEXT NULL;
```

`MODIFY` replaces the whole column definition, so repeat any attributes you want to keep. `SHOW CREATE TABLE users;` prints the current ones.

## Fix 4: the field is 'id'

The primary key was created without `AUTO_INCREMENT`:

```sql
ALTER TABLE users MODIFY id INT NOT NULL AUTO_INCREMENT;
```

Keep the column's existing type (for example `BIGINT UNSIGNED`). The column must be a key; if it isn't one yet, add `PRIMARY KEY` at the end. If another table references it, MySQL refuses with error 1833, and you need to drop that foreign key first and add it back afterwards.

## Fix 5: Laravel says it's missing, but you passed it

With `User::create([...])`, attributes that aren't in the model's `$fillable` array are silently discarded, so the column never reaches the query. Add it:

```php
protected $fillable = ['email', 'status'];
```

## Why not just disable strict mode?

Many answers suggest removing `STRICT_TRANS_TABLES` from `sql_mode`. The error then becomes a warning, and MySQL stores an implicit value: an empty string for text, `0` for numbers. You end up with users whose email is `''` and no sign that anything went wrong. Use it only as a stopgap for an old application you can't change.

## Error 1364 or 1048?

`Column 'status' cannot be null` (1048) means you *did* send the column, with the value `NULL`. A default doesn't help there, because an explicit `NULL` isn't replaced by it. Leave the column out of the statement or write `DEFAULT` as its value.
