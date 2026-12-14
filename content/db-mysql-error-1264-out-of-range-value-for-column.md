---
error: "ERROR 1264 (22003): Out of range value for column"
error_full: |
  ERROR 1264 (22003): Out of range value for column 'phone' at row 1
  SQLSTATE[22003]: Numeric value out of range: 1264 Out of range value for column 'amount' at row 1
cat: database
description: "You inserted or updated a number that doesn't fit the column's numeric type (for example more than 2147483647 in an INT, a negative value in an UNSIGNED column, or too many digits for a DECIMAL)."
tldr: "Check the column type with `SHOW CREATE TABLE t;` and widen it, e.g. `ALTER TABLE t MODIFY amount BIGINT;` or `DECIMAL(12,2)`. Store phone numbers, ZIP codes and IDs from other systems as `VARCHAR`, not integers."
keywords: mysql error 1264 22003 out of range value for column int bigint unsigned decimal tinyint phone number strict mode alter table modify mariadb laravel
related: [db-mysql-error-1265-data-truncated-for-column, db-mysql-error-1406-data-too-long-for-column, db-mysql-error-1366-incorrect-string-value]
---
## What it means

Every MySQL numeric type has a fixed range. In strict SQL mode (the default since MySQL 5.7), a value outside that range is rejected with error 1264 instead of being silently clipped to the maximum.

| Type | Signed range | UNSIGNED range |
|---|---|---|
| TINYINT | -128 to 127 | 0 to 255 |
| SMALLINT | -32768 to 32767 | 0 to 65535 |
| MEDIUMINT | -8388608 to 8388607 | 0 to 16777215 |
| INT | -2147483648 to 2147483647 | 0 to 4294967295 |
| BIGINT | about ±9.22 × 10^18 | 0 to about 1.8 × 10^19 |

`DECIMAL(M,D)` holds M digits in total with D after the point, so `DECIMAL(5,2)` goes up to `999.99`.

Check the column:

```sql
SHOW CREATE TABLE orders\G
```

## Cause 1: the number is bigger than the type allows

Totals, counters, file sizes and IDs from external systems (Twitter/Discord IDs, Unix timestamps in milliseconds) often exceed `INT`. Widen the column:

```sql
ALTER TABLE orders MODIFY amount BIGINT NOT NULL;
ALTER TABLE orders MODIFY price DECIMAL(12,2) NOT NULL;
```

Repeat any `NOT NULL`, `DEFAULT` or `UNSIGNED` attributes in `MODIFY`, because it replaces the whole column definition. On big tables, `ALTER` rewrites the table, so schedule it.

## Cause 2: phone numbers, ZIP codes and similar "numbers"

`5551234567` is larger than a signed INT. These values aren't quantities: they can have leading zeros, `+` and spaces. Use a string type:

```sql
ALTER TABLE users MODIFY phone VARCHAR(20);
```

## Cause 3: negative value in an UNSIGNED column

`UNSIGNED` columns reject anything below 0. This also hits subtraction: `UPDATE stock SET qty = qty - 5` fails when `qty` is 3. Either remove `UNSIGNED`, or guard the update:

```sql
UPDATE stock SET qty = qty - 5 WHERE id = 7 AND qty >= 5;
```

Note that subtracting two UNSIGNED values in a `SELECT` that goes negative raises a related error (1690 "BIGINT UNSIGNED value is out of range").

## Cause 4: DECIMAL precision too small

`DECIMAL(5,2)` can't store `1234.50`. Increase M (total digits): `DECIMAL(10,2)`. Extra digits after the decimal point are rounded, not rejected, so the error is about the integer part.

## Cause 5: TINYINT(1) used for more than booleans

Frameworks map booleans to `TINYINT(1)`. The `(1)` is only a display width; the column still holds -128..127. Writing a larger code or status number there needs `SMALLINT` or `INT`.

## About disabling strict mode

Removing `STRICT_TRANS_TABLES` from `sql_mode` makes MySQL store the nearest allowed value (e.g. 2147483647) with a warning. This silently corrupts data, so fix the column type instead.
