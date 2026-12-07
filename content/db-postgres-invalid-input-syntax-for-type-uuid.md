---
error: "ERROR: invalid input syntax for type uuid"
error_full: |
  ERROR:  invalid input syntax for type uuid: "undefined"
  SQL state: 22P02
cat: database
description: "Postgres tried to convert a string that is not a valid UUID (often an empty string, \"undefined\", \"null\" or a numeric id) into a uuid value. Validate or convert the value before it reaches the query."
tldr: "Look at the value in quotes in the message. `\"\"` -> send NULL instead (`NULLIF(col, '')::uuid` in SQL); `\"undefined\"`/`\"null\"` -> the app passed a missing variable, fix the route/param; a number like `\"42\"` -> you're querying a uuid column with an integer id. Validate input with a UUID regex and return 400/404 instead of a 500."
keywords: postgres invalid input syntax for type uuid 22P02 undefined empty string null uuid cast nullif prisma typeorm sequelize express route param validate uuid
related: [db-postgres-invalid-input-syntax-for-type-integer, db-postgres-operator-does-not-exist-integer-text, db-postgres-column-does-not-exist]
---
## What it means

Columns of type `uuid` accept only the canonical form (`a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11`) and a few accepted variants (uppercase, no hyphens, braces). Anything else fails with SQLSTATE `22P02` (invalid_text_representation). The text in quotes is the exact value Postgres received, and it usually tells you the cause directly.

## Cause 1: `"undefined"` or `"null"` from the application

A JavaScript variable that was `undefined` or `null` got converted to the string `"undefined"` / `"null"` - typically a route parameter or query string:

```js
// GET /users/undefined  because the frontend built the URL before the id loaded
app.get("/users/:id", async (req, res) => {
  const { rows } = await pool.query("SELECT * FROM users WHERE id = $1", [req.params.id]);
});
```

Fix the caller (don't request until the id exists), and validate on the server:

```js
const UUID_RE = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
if (!UUID_RE.test(req.params.id)) return res.status(404).json({ error: "Not found" });
```

Watch for route ordering too: `/users/:id` declared before `/users/me` makes `"me"` hit the uuid query.

## Cause 2: empty string `""`

Forms and CSV imports send empty strings for "no value". A uuid column can't hold `''`; use NULL:

```sql
INSERT INTO orders (id, coupon_id) VALUES ($1, NULLIF($2, '')::uuid);
```

In application code convert `""` to `null` before saving.

## Cause 3: integer ids against a uuid column

`"42"` in the message means code still uses old numeric ids (or the wrong column) after a migration to uuid keys. Query by the right column, or compare as text if you really need to:

```sql
SELECT * FROM users WHERE legacy_id = 42;
```

## Cause 4: bulk data with bad values

Find invalid rows in a text column before casting it (e.g. in a migration `ALTER COLUMN ... TYPE uuid USING col::uuid`):

```sql
SELECT id, ref
FROM staging
WHERE ref !~* '^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$';
```

On PostgreSQL 16+ you can also use `pg_input_is_valid(ref, 'uuid')`.

Fix or NULL those rows, then run the conversion:

```sql
ALTER TABLE staging ALTER COLUMN ref TYPE uuid USING NULLIF(ref, '')::uuid;
```

## Cause 5: ORMs

- **Prisma**: an invalid id passed to `findUnique({ where: { id } })` on a `@db.Uuid` field produces this error from the database; validate first.
- **TypeORM / Sequelize**: `findOne({ where: { id: undefined } })` behaves differently per version; never pass unchecked params.

Need valid test values? Use the [UUID generator](/tools/uuid-generator/).
