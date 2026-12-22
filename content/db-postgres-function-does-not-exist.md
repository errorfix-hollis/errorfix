---
error: "ERROR: function does not exist"
error_full: |
  ERROR:  function round(double precision, integer) does not exist
  LINE 1: SELECT round(avg_price, 2) FROM products;
                 ^
  HINT:  No function matches the given name and argument types. You might need to add explicit type casts.
cat: database
description: "PostgreSQL found no function with that name and those argument types. Usually an argument needs a cast (round(x::numeric, 2)), an extension isn't installed, or the function is in another schema. Here is how to find which."
tldr: "Read the types in the message, then cast to a type the function accepts, e.g. `round(avg_price::numeric, 2)` or `lower(id::text)`. List existing signatures with `\\df round`. For `uuid_generate_v4()` run `CREATE EXTENSION IF NOT EXISTS \"uuid-ossp\";` or use built-in `gen_random_uuid()` (PostgreSQL 13+). For your own functions, check the schema and `search_path` or call it as `myschema.fn(...)`."
keywords: postgres postgresql error function does not exist no function matches the given name and argument types explicit type casts round double precision uuid_generate_v4 extension search_path schema
related: [db-postgres-operator-does-not-exist-integer-text, db-postgres-column-is-of-type-but-expression-is-of-type, db-postgres-relation-does-not-exist]
---
## What it means

PostgreSQL supports function **overloading**: the same name can exist with different argument types. A function call is resolved by name *and* argument types, in the schemas on your `search_path`. The error shows the name with the types it was called with, for example `round(double precision, integer)`. If no function matches (even after implicit casts), you get this error.

So the function might exist, but not for those types, or not where PostgreSQL is looking.

Check what exists:

```sql
\df round                -- in psql
\df *.my_function        -- in all schemas
```

or in any client:

```sql
SELECT n.nspname AS schema, p.proname, pg_get_function_identity_arguments(p.oid) AS args
FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
WHERE p.proname = 'round';
```

## Cause 1: the argument types don't match

The classic: `round(value, digits)` only exists for `numeric`, not for `double precision` (`float8`) or `real`:

```sql
SELECT round(avg_price, 2) FROM products;   -- avg_price is double precision
```

### Fix 1

Cast to a type the function accepts:

```sql
SELECT round(avg_price::numeric, 2) FROM products;
SELECT round(CAST(avg_price AS numeric), 2) FROM products;
```

Other common cases:

```sql
lower(id::text)        -- lower(integer) does not exist
length(zip::text)      -- length(integer) does not exist
```

A parameter from an ORM or driver may arrive as `unknown` or `text`. Cast the placeholder: `WHERE created_at > $1::timestamptz`.

## Cause 2: the function comes from an extension

```
ERROR:  function uuid_generate_v4() does not exist
ERROR:  function similarity(text, unknown) does not exist
ERROR:  function crypt(unknown, text) does not exist
```

These come from `uuid-ossp`, `pg_trgm` and `pgcrypto`.

### Fix 2

Install the extension in the database you are connected to (it is per database, and per schema):

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

For UUIDs on PostgreSQL 13 and later, the built-in `gen_random_uuid()` needs no extension:

```sql
ALTER TABLE users ALTER COLUMN id SET DEFAULT gen_random_uuid();
```

If the extension is already installed but in another schema (for example `extensions` on Supabase), call it schema-qualified: `extensions.uuid_generate_v4()`.

## Cause 3: wrong schema or search_path

Your function was created in a schema that is not on the current `search_path`, or you are connected to a different database.

### Fix 3

```sql
SHOW search_path;
SELECT current_database();
```

Call it with the schema, `SELECT myschema.calc_total(42);`, or add the schema: `SET search_path TO myschema, public;` (use `ALTER ROLE ... SET search_path` to make it permanent).

## Cause 4: name case or argument count

A function created with quotes, `CREATE FUNCTION "CalcTotal"(...)`, must be called with quotes: `"CalcTotal"(...)`. Unquoted names are folded to lowercase. Also check the number of arguments; a version with a default parameter or a different count may be the only one that exists.
