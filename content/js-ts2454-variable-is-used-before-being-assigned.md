---
error: "TS2454: Variable 'x' is used before being assigned."
error_full: |
  error TS2454: Variable 'result' is used before being assigned.
cat: javascript
description: "TypeScript's control-flow analysis found a path where a `let` variable is read before any value was assigned to it. Here's how to restructure the code, give it an initial value, or tell the compiler what you know."
tldr: "Make sure every path assigns the variable before it's read: give it an initial value (`let result: string | undefined;` or `let result = ''`), add an `else`/`default` branch that assigns or throws, or move the code that reads it inside the branch. Only if you're sure it's always assigned, use a definite assignment assertion: `let result!: string;`."
keywords: typescript ts2454 variable is used before being assigned let definite assignment assertion strict control flow analysis switch default try catch undefined
related: [js-ts2564-property-has-no-initializer, js-ts2532-object-is-possibly-undefined, js-ts2448-block-scoped-variable-used-before-its-declaration]
---
## What it means

You declared a variable with a type but no initial value, then read it. TypeScript traced every code path between the declaration and the read and found at least one where no assignment happens. With `strict` (specifically `strictNullChecks`), it reports TS2454 because the value on that path would be `undefined`, which isn't in the declared type.

```ts
let label: string;
if (count > 0) {
  label = 'some';
}
console.log(label);   // TS2454: when count <= 0, label was never assigned
```

This is different from TS2448 (`used before its declaration`), which is about the order of `let`/`const` declarations.

## Fix 1: cover every branch

Add the missing branch so all paths assign:

```ts
let label: string;
if (count > 0) {
  label = 'some';
} else {
  label = 'none';
}
```

Or, simpler, use an expression:

```ts
const label = count > 0 ? 'some' : 'none';
```

## Fix 2: switch without default

```ts
let color: string;
switch (status) {
  case 'ok':   color = 'green'; break;
  case 'fail': color = 'red'; break;
}
use(color);   // TS2454 unless 'status' is a union that's fully covered
```

Add a `default` that assigns or throws:

```ts
  default:
    throw new Error(`unknown status: ${status}`);
```

If `status` is a union type like `'ok' | 'fail'` and every member has a case, TypeScript can usually see that the switch is exhaustive and the error goes away. If it still complains, the `default` branch above fixes it either way.

## Fix 3: assignment inside try

```ts
let data: Config;
try {
  data = JSON.parse(text);
} catch (e) {
  console.error(e);
}
use(data);   // TS2454: if parse threw, data is unassigned
```

Either return/throw in the `catch`, assign a fallback there, or move the code that uses `data` into the `try`:

```ts
let data: Config;
try {
  data = JSON.parse(text);
} catch (e) {
  throw new Error('invalid config', { cause: e });
}
use(data);   // ok
```

(The `{ cause }` option needs `lib` ES2022 or newer.)

## Fix 4: initialise it, and allow the empty state in the type

If "no value yet" is a real state, say so:

```ts
let user: User | undefined;
// ...
if (user) {
  greet(user);
}
```

Or give it a sensible starting value: `let total = 0;`, `let items: Item[] = [];`.

## Fix 5: assignment in a callback

TypeScript doesn't know when (or whether) a callback runs:

```ts
let first: string;
items.forEach((i) => { first = i.name; });
console.log(first);   // TS2454
```

Use a construct whose result you can read directly, e.g. `const first = items[0]?.name;` or a `for...of` loop.

## Last resort: definite assignment assertion

If you know it's always assigned (for example by a function TypeScript can't see into), add `!` to the declaration:

```ts
let conn!: Connection;
init(() => { conn = open(); });
conn.query('...');
```

This switches off the check for that variable, so a real bug there becomes a runtime `undefined` error. Prefer the fixes above.
