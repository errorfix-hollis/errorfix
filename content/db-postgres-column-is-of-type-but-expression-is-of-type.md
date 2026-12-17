---
error: "ERROR: column \"x\" is of type integer but expression is of type text"
error_full: |
  ERROR:  column "age" is of type integer but expression is of type text
  LINE 1: INSERT INTO users (name, age) SELECT name, age_text FROM staging;
                                                     ^
  HINT:  You will need to rewrite or cast the expression.
cat: database
description: "You are inserting or updating a column with a value whose type PostgreSQL won't convert implicitly, e.g. a text column or text-typed parameter into an integer, jsonb, uuid, timestamp or enum column. Cast the value or send the parameter with the right type."
tldr: "Add an explicit cast: `SELECT name, age_text::integer FROM staging` or `VALUES ($1::integer)`. In Java/JDBC use `setInt`/`setObject` instead of `setString`, or add `stringtype=unspecified` to the JDBC URL so strings are sent untyped. For jsonb use `$1::jsonb`; for enums `$1::my_enum`."
keywords: postgres column is of type integer but expression is of type text you will need to rewrite or cast the expression jsonb character varying uuid timestamp enum jdbc setstring stringtype unspecified cast insert select case coalesce
related: [db-postgres-operator-does-not-exist-integer-text, db-postgres-invalid-input-syntax-for-type-integer, db-postgres-invalid-input-syntax-for-type-uuid]
---
## What it means

PostgreSQL only applies *assignment casts* automatically when storing a value into a column. There is no automatic assignment cast from `text`/`varchar` to `integer`, `jsonb`, `uuid`, `boolean`, `timestamp` or enum types. So when the expression already has type `text`, you get this error with the same family of variants:

```
column "data" is of type jsonb but expression is of type character varying
column "id" is of type uuid but expression is of type text
column "status" is of type order_status but expression is of type text
```

A plain quoted literal like `'42'` is fine (it is "unknown" type and gets converted). The problem is a value that is *already typed* text: a text column, a function result, a `CASE`/`COALESCE` branch, or a driver parameter sent as varchar.

## Cause 1: INSERT ... SELECT or UPDATE from a text column

```sql
-- fails
INSERT INTO users (name, age) SELECT name, age_text FROM staging;

-- works
INSERT INTO users (name, age) SELECT name, age_text::integer FROM staging;
UPDATE users SET age = s.age_text::int FROM staging s WHERE s.id = users.id;
```

If some values aren't valid numbers, the cast then fails with `invalid input syntax for type integer`. Clean them first, e.g. `NULLIF(trim(age_text), '')::int`.

## Cause 2: CASE or COALESCE mixing types

```sql
-- the '' branch makes the whole expression text
UPDATE users SET age = CASE WHEN x THEN NULL ELSE '' END;
```

Make every branch the column's type: `CASE WHEN x THEN NULL ELSE 0 END`, or cast the whole expression.

## Cause 3: the driver sends parameters as varchar (JDBC, ORMs)

With pgjdbc, `PreparedStatement.setString()` sends the parameter typed as `varchar`, so this fails for integer, jsonb, uuid and enum columns:

```java
ps.setString(1, "42");            // column age integer -> error
```

Fixes, best first:

```java
ps.setInt(1, 42);                                   // correct Java type
ps.setObject(1, UUID.fromString(s));                // uuid
ps.setObject(1, json, java.sql.Types.OTHER);        // jsonb, enum
```

Or cast in SQL: `INSERT INTO t (data) VALUES (?::jsonb)`.

As a global switch, the pgjdbc connection parameter `stringtype=unspecified` sends `setString` values untyped so the server infers the type:

```
jdbc:postgresql://localhost:5432/app?stringtype=unspecified
```

With Hibernate/JPA mapping a `String` field to a `jsonb` column, either use a proper JSON type mapping (Hibernate 6: `@JdbcTypeCode(SqlTypes.JSON)`) or the `stringtype=unspecified` parameter.

## Cause 4: wrong column order

`INSERT INTO users VALUES ('Ann', 'ann@x.com', 30)` without a column list maps values by table column position. If the table's order is different from what you assumed, text lands in an integer column. Always list the columns:

```sql
INSERT INTO users (name, email, age) VALUES ('Ann', 'ann@x.com', 30);
```

## Cause 5: enum columns

```sql
INSERT INTO orders (status) SELECT status_text FROM import;           -- error
INSERT INTO orders (status) SELECT status_text::order_status FROM import;
```

If you control the schema and only need to allow it in assignments, `CREATE CAST (text AS order_status) WITH INOUT AS ASSIGNMENT;` also works, but explicit casts in queries are clearer.
