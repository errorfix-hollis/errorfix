---
error: "TS7006: Parameter 'x' implicitly has an 'any' type."
error_full: |
  src/utils.ts:3:22 - error TS7006: Parameter 'value' implicitly has an 'any' type.

  3 export function format(value) {
                           ~~~~~
cat: javascript
description: "With `noImplicitAny` (part of `strict`), TypeScript won't silently type a parameter as `any` when it can't infer a type. You need to annotate the parameter, or give the function a context TypeScript can infer from."
tldr: "Add a type annotation: `function format(value: string)`. For callbacks and event handlers, type the variable or use the right event type (`(e: React.ChangeEvent<HTMLInputElement>) => ...`). For destructured params, annotate the whole object: `({ id, name }: Props)`. Use `unknown` rather than `any` if the type is truly unknown."
keywords: typescript ts7006 parameter implicitly has an any type noimplicitany strict type annotation callback event handler destructuring react props jsdoc checkjs
related: [js-ts7053-element-implicitly-has-an-any-type, js-ts7016-could-not-find-a-declaration-file-for-module, js-ts2345-argument-of-type-is-not-assignable-to-parameter]
---
## What it means

TypeScript infers most types, but it can't infer a function parameter from nothing:

```ts
function format(value) {        // what is value?
  return value.toFixed(2);
}
```

Without `noImplicitAny`, `value` would silently become `any` and lose all type checking. With it (and `"strict": true` turns it on), TypeScript reports TS7006 instead. The fix is to say what the parameter is.

## Fix 1: annotate the parameter

```ts
function format(value: number): string {
  return value.toFixed(2);
}

const add = (a: number, b: number) => a + b;
```

Optional and default parameters:

```ts
function greet(name?: string) { /* ... */ }
function retry(times = 3) { /* number, inferred from the default */ }
```

## Fix 2: destructured parameters

Annotate the whole pattern, not each name. `({ id: number })` would *rename* `id` to a variable called `number`:

```ts
type Props = { id: number; name: string };

function User({ id, name }: Props) { /* ... */ }
```

## Fix 3: callbacks get their type from context

Inline callbacks are inferred from the function they're passed to:

```ts
[1, 2, 3].map(n => n * 2);          // n: number, no error
```

The error appears when the callback is defined separately, or passed to something typed as `any`:

```ts
const double = n => n * 2;          // TS7006: no context
const double = (n: number) => n * 2;
```

Typing the variable works too:

```ts
const onDone: (result: string) => void = result => console.log(result);
```

## Fix 4: React event handlers

Handlers defined outside the JSX have no context. Use React's event types:

```tsx
function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
  setText(e.target.value);
}

function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
  e.preventDefault();
}

const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => { /* ... */ };
```

Or write the handler inline (`onChange={e => setText(e.target.value)}`) and the type is inferred.

## Fix 5: the type really is unknown

Prefer `unknown` over `any`: it forces you to narrow before use.

```ts
function log(data: unknown) {
  if (typeof data === 'string') console.log(data.toUpperCase());
}
```

Use an explicit `any` only as a deliberate escape hatch: `(x: any)` silences TS7006 for that parameter.

## Fix 6: JavaScript files with checkJs

In `.js` files checked by TypeScript (`checkJs` or `// @ts-check`), annotate with JSDoc:

```js
/**
 * @param {number} value
 * @returns {string}
 */
function format(value) {
  return value.toFixed(2);
}
```

## Turning it off

While migrating a JavaScript codebase you can disable the check in `tsconfig.json`:

```json
{ "compilerOptions": { "strict": true, "noImplicitAny": false } }
```

This keeps the other strict checks. Treat it as temporary: every unannotated parameter becomes `any` and errors that TypeScript could catch go unnoticed.
