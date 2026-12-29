---
error: "ERROR 1136 (21S01): Column count doesn't match value count at row 1"
error_full: |
  ERROR 1136 (21S01): Column count doesn't match value count at row 1
  ER_WRONG_VALUE_COUNT_ON_ROW: Column count doesn't match value count at row 1
cat: database
description: "An INSERT supplies more or fewer values than the columns it targets. List the columns explicitly and give each row exactly one value per column."
tldr: "Name the columns: `INSERT INTO users (name, email) VALUES ('Ann', 'ann@example.com');`. Count the values in the row number shown in the error. If the INSERT looks right, check the table's triggers with `SHOW TRIGGERS`."
keywords: mysql error 1136 21S01 column count doesn't match value count at row 1 insert into values select er_wrong_value_count_on_row trigger bulk insert
related: [db-mysql-error-1364-field-doesnt-have-a-default-value, db-mysql-error-1054-unknown-column-in-field-list, db-mysql-error-1064-you-have-an-error-in-your-sql-syntax]
---
## What it means

MySQL compares the number of target columns with the number of values in each row, and they differ. Nothing was inserted by that statement. The row number counts the value lists in the statement, so `at row 2` means the second `(...)` group.

The examples use this table:

```sql
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(20) NOT NULL,
  email VARCHAR(50),
  created TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## Cause 1: no column list

Without a column list, you must supply a value for every column, including the auto-increment id and columns with defaults:

```sql
-- Wrong: 4 columns, 2 values
INSERT INTO users VALUES ('Ann', 'ann@example.com');

-- Right
INSERT INTO users (name, email) VALUES ('Ann', 'ann@example.com');
```

This is also why an old INSERT breaks after someone adds a column. A column list keeps it working, as long as the new column is nullable or has a default. If you really want every column, use `DEFAULT` as a placeholder:

```sql
INSERT INTO users VALUES (DEFAULT, 'Ann', 'ann@example.com', DEFAULT);
```

## Cause 2: one row in a bulk insert is short

```sql
-- Error at row 2
INSERT INTO users (name, email) VALUES
  ('Ann', 'ann@example.com'),
  ('Bob');

-- Right
INSERT INTO users (name, email) VALUES
  ('Ann', 'ann@example.com'),
  ('Bob', NULL);
```

## Cause 3: quotes or parentheses in the wrong place

`'Al,Bo'` is one value; `'Al','Bo'` is two. An extra pair of parentheses also turns the whole row into a single value:

```sql
-- Wrong
INSERT INTO users (name, email) VALUES (('Cy', 'cy@example.com'));

-- Right
INSERT INTO users (name, email) VALUES ('Cy', 'cy@example.com');
```

If the SQL is built by joining strings, print the final statement and count. The [SQL formatter](/tools/sql-formatter/) makes long ones readable. Better still, use placeholders so a comma or quote in the data can't change the number of values.

## Cause 4: INSERT ... SELECT with different columns

```sql
-- Wrong: archive has 2 columns, users has 4
INSERT INTO archive SELECT * FROM users;

-- Right
INSERT INTO archive (id, name) SELECT id, name FROM users;
```

Compare the two tables with `SHOW COLUMNS FROM users;` and `SHOW COLUMNS FROM archive;`.

## Cause 5: a trigger contains the broken INSERT

If your statement is correct, a trigger on the table may be running another INSERT that isn't. MySQL reports the same error without naming the trigger:

```sql
SHOW TRIGGERS;
```

Look at the `Statement` column for an `INSERT INTO log VALUES (...)` without a column list. Drop the trigger and create it again with the columns named.

## Cause 6: wrong nesting in Node's mysql2

With `query()` and a bulk `VALUES ?`, the parameter is an array of rows inside the parameters array:

```js
const rows = [['Ann', 'ann@example.com'], ['Bob', 'bob@example.com']];
await pool.query('INSERT INTO users (name, email) VALUES ?', [rows]);
```

For a single row, use one `?` per value:

```js
await pool.query('INSERT INTO users (name, email) VALUES (?, ?)', ['Ann', 'ann@example.com']);
```
