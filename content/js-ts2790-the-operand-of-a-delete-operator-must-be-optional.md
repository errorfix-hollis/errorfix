---
error: "TS2790: The operand of a 'delete' operator must be optional."
error_full: |
  error TS2790: The operand of a 'delete' operator must be optional.
cat: javascript
description: "With strictNullChecks, TypeScript won't let you delete a property the type says is required, because the object would no longer match its type. Make the property optional or build a new object without it."
tldr: "Don't delete required properties. Create a copy without the field instead: `const { password, ...safeUser } = user;`. If the property really can be absent, mark it optional in the type (`password?: string`). Typing the result as `Omit<User, 'password'>` keeps everything type-safe."
keywords: ts2790 the operand of a delete operator must be optional typescript delete property strictnullchecks omit destructuring rest remove property from object type optional property
related: [js-ts2322-type-is-not-assignable-to-type, js-ts2741-property-is-missing-in-type-but-required-in-type, js-ts2339-property-does-not-exist-on-type]
---
## What it means

```ts
interface User {
  id: number;
  email: string;
  password: string;
}

function toPublic(user: User) {
  delete user.password;   // TS2790
  return user;
}
```

After `delete`, `user.password` would be `undefined`, but the type `User` promises it is always a `string`. TypeScript (from version 4.0, when `strictNullChecks` or `strict` is on) reports TS2790 for `delete` on a property whose type doesn't allow `undefined` (it isn't optional and isn't typed `any`, `unknown` or `... | undefined`).

## Fix 1: create a new object without the property (recommended)

Use object rest destructuring. It doesn't mutate the original and gives a correctly typed result:

```ts
function toPublic(user: User) {
  const { password, ...publicUser } = user;
  return publicUser;   // type: { id: number; email: string }
}
```

If a linter complains that `password` is unused, rename it to an underscore name (`password: _password`) or adjust the rule's ignore pattern.

To name the resulting type, use `Omit`:

```ts
type PublicUser = Omit<User, "password">;

function toPublic(user: User): PublicUser {
  const { password, ...rest } = user;
  return rest;
}
```

## Fix 2: the property really is optional

If objects of this type can legitimately lack the field, say so in the type:

```ts
interface User {
  id: number;
  email: string;
  password?: string;
}

delete user.password;   // OK
```

Only do this if it's true everywhere the type is used; otherwise every reader now has to handle `undefined`.

## Fix 3: deleting dynamic keys from a dictionary

For maps of arbitrary keys, use an index signature or `Record<string, ...>`, which allows `delete`:

```ts
const cache: Record<string, number> = {};
cache["a"] = 1;
delete cache["a"];   // OK: index signature properties can be deleted
```

A `Record` with fixed keys, such as `Record<"a" | "b", number>`, makes every key required, so `delete` gives TS2790. Use `Partial<Record<"a" | "b", number>>` there.

Better still, use a `Map`, which is built for adding and removing keys:

```ts
const cache = new Map<string, number>();
cache.set("a", 1);
cache.delete("a");
```

## Fix 4: deliberate mutation of a typed object

If you must mutate in place (for example, stripping a field from a large object before serializing it), widen the type at that point so the code is honest about it:

```ts
const obj: Partial<User> = user;
delete obj.password;
```

Avoid silencing the error with `// @ts-ignore` or `as any`: the rest of your code will still believe `password` is a string.

## Why not turn strictNullChecks off?

Disabling `strictNullChecks` hides this error but also hides every possible `null`/`undefined` bug in the project. Fixing the few `delete` calls is far cheaper.
