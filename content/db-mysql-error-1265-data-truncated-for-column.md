---
error: "ERROR 1265 (01000): Data truncated for column"
error_full: |
  ERROR 1265 (01000): Data truncated for column 'status' at row 1
  SQLSTATE[01000]: Warning: 1265 Data truncated for column 'price' at row 1
cat: database
description: "MySQL couldn't store the value in the column without changing it: an ENUM/SET value that isn't in the list, a string that only partly converts to a number, or existing rows that don't fit a column type you are changing. In strict SQL mode this is an error; otherwise a warning."
tldr: "Find the offending value and make it fit the column: add the value to the ENUM (`ALTER TABLE t MODIFY status ENUM('new','paid','shipped')`), send clean numbers/dates from your app, or clean existing rows before an `ALTER TABLE ... MODIFY`. Don't just turn off strict mode — that silently stores truncated data."
keywords: mysql error 1265 data truncated for column at row 1 sqlstate 01000 enum strict mode alter table modify load data infile decimal mariadb
related: [db-mysql-error-1406-data-too-long-for-column, db-mysql-error-1366-incorrect-string-value, db-mysql-error-1064-you-have-an-error-in-your-sql-syntax]
---
## What it means

The value you're writing to the named column can't be stored exactly as given, so MySQL would have to truncate or convert it. With a strict SQL mode (`STRICT_TRANS_TABLES`, the default in MySQL 5.7+), the statement fails with error 1265. Without strict mode, MySQL stores an adjusted value and raises a warning instead — which is how bad data ends up in tables.

Check your mode:

```sql
SELECT @@SESSION.sql_mode;
```

The column name and row number in the message tell you exactly where to look. (For too-long strings you normally get the related error 1406, "Data too long for column".)

## Cause 1: value not in an ENUM or SET

The most common case:

```sql
CREATE TABLE orders (id INT, status ENUM('new','paid'));
INSERT INTO orders VALUES (1, 'shipped');
-- ERROR 1265 (01000): Data truncated for column 'status' at row 1
```

Check the allowed values and add the missing one:

```sql
SHOW COLUMNS FROM orders LIKE 'status';
ALTER TABLE orders MODIFY status ENUM('new','paid','shipped');
```

Keep the existing values in the same order, otherwise stored values may map to different labels. Also check for case/whitespace differences such as `'Paid '` coming from the application. If the list changes often, a `VARCHAR` column or a lookup table with a foreign key is easier to maintain.

## Cause 2: string that isn't a clean number

Numbers formatted for humans — `'1,299.00'`, `'12 kg'`, `'$5'` — don't convert cleanly to a number. Which error you get depends on the column type and the value. On MySQL 8.4 in strict mode:

- `INT` column: `'12 kg'` (starts with digits) gives 1265; `'$5'` and `''` give error 1366, "Incorrect integer value".
- `DECIMAL` column: all of these give error 1366, "Incorrect decimal value".
- `DOUBLE` column: `'12 kg'` and `'abc'` give 1265.

The fix is the same for both errors. Clean the values before inserting:

```python
price = Decimal(raw.replace(",", "").strip("$ "))
cursor.execute("INSERT INTO products (price) VALUES (%s)", (price,))
```

Always use parameterised queries so the driver sends proper types.

## Cause 3: changing a column type with existing data

```sql
ALTER TABLE orders MODIFY status ENUM('new','paid');
-- ERROR 1265 ... at row 42
```

Some existing rows contain values the new type can't hold. Find them first:

```sql
SELECT id, status FROM orders WHERE status NOT IN ('new','paid');
-- for a numeric conversion:
SELECT id, amount FROM orders WHERE amount NOT REGEXP '^-?[0-9]+(\\.[0-9]+)?$';
```

Fix or delete those rows, then run the `ALTER TABLE` again.

## Cause 4: LOAD DATA / CSV imports

Imports trigger it when fields don't line up with columns, for example:

- Windows line endings: the last column gets a trailing `\r`. Add `LINES TERMINATED BY '\r\n'`.
- Wrong delimiter or unquoted commas inside values, shifting text into numeric columns.
- Empty fields for numeric/date columns (these report error 1366 or 1292 instead of 1265). Load them into a variable and convert:

```sql
LOAD DATA LOCAL INFILE 'orders.csv' INTO TABLE orders
FIELDS TERMINATED BY ',' ENCLOSED BY '"'
LINES TERMINATED BY '\r\n'
IGNORE 1 LINES
(id, @amount, status)
SET amount = NULLIF(@amount, '');
```

Check a file's line endings with the [line ending inspector](/tools/line-ending-whitespace-inspector/).

## Why not just disable strict mode?

Removing `STRICT_TRANS_TABLES` makes the error go away by storing a *different* value than you sent (an empty ENUM, a truncated number). Run `SHOW WARNINGS;` after such an insert to see what was changed. Fix the data instead; disable strict mode only for a legacy application you can't change, and only for its session:

```sql
SET SESSION sql_mode = REPLACE(@@SESSION.sql_mode, 'STRICT_TRANS_TABLES', '');
```
