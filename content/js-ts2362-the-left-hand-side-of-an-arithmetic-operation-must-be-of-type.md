---
error: "TS2362: The left-hand side of an arithmetic operation must be of type 'any', 'number', 'bigint' or an enum type."
error_full: |
  error TS2362: The left-hand side of an arithmetic operation must be of type 'any', 'number', 'bigint' or an enum type.
  error TS2363: The right-hand side of an arithmetic operation must be of type 'any', 'number', 'bigint' or an enum type.
cat: javascript
description: "TypeScript only allows `-`, `*`, `/`, `%` and `**` on numbers, bigints and enums. Usually you are subtracting two `Date` objects, or doing math on a `string` (form input, query param, env var) or a possibly-undefined value."
tldr: "Convert to a number explicitly. Dates: `end.getTime() - start.getTime()`. Strings: `Number(value)` or `parseInt(value, 10)` before the math. Possibly undefined: narrow first (`if (x !== undefined)`) or use a default (`(x ?? 0) * 2`)."
keywords: typescript ts2362 ts2363 left-hand side right-hand side arithmetic operation must be of type any number bigint enum date subtraction gettime string number parseint
related: [js-ts2322-type-is-not-assignable-to-type, js-ts2345-argument-of-type-is-not-assignable-to-parameter, js-ts2532-object-is-possibly-undefined]
---
## What it means

JavaScript happily coerces values in arithmetic (`"5" * 2` is `10`, `date2 - date1` is milliseconds). TypeScript deliberately rejects that for the operators `-`, `*`, `/`, `%`, `**` and the unary/bitwise ones, because implicit coercion is a common source of bugs. TS2362 refers to the left operand, TS2363 to the right one. (`+` is different: with a string it concatenates, which TypeScript allows.)

## Cause 1: subtracting dates

The most common case:

```ts
const start = new Date("2026-01-01");
const end = new Date();
const ms = end - start;               // TS2362 + TS2363
```

Fix by converting to timestamps:

```ts
const ms = end.getTime() - start.getTime();
const days = ms / (1000 * 60 * 60 * 24);
```

`+end - +start` and `Number(end) - Number(start)` also work, but `getTime()` is the clearest. To inspect a timestamp value, try the [Unix timestamp converter](/tools/unix-timestamp-converter/).

## Cause 2: the value is a string

Input values, URL params, `localStorage`, `process.env` and many JSON fields are strings:

```ts
const qty = (document.getElementById("qty") as HTMLInputElement).value;
const total = qty * price;             // TS2362: qty is string
```

Convert once, and handle bad input:

```ts
const qty = Number(input.value);       // or input.valueAsNumber for <input type="number">
if (Number.isNaN(qty)) throw new Error("not a number");
const total = qty * price;
```

For env vars: `const port = parseInt(process.env.PORT ?? "3000", 10);`

## Cause 3: union types including undefined or string

```ts
function area(w: number | undefined, h: number) {
  return w * h;                        // TS18048 / TS2362 depending on settings
}
```

Narrow or default:

```ts
return (w ?? 0) * h;
// or
if (w === undefined) return 0;
return w * h;
```

A value typed `string | number` must be converted too: `Number(v) * 2`.

## Cause 4: `any` lost, `unknown` or `object` instead

Values typed `unknown` (e.g. `catch (e)`, `JSON.parse` results passed through a typed helper, `response.json()` in some setups) are not numbers. Validate them:

```ts
const data: unknown = await res.json();
if (typeof data === "object" && data !== null && typeof (data as any).count === "number") {
  const doubled = (data as { count: number }).count * 2;
}
```

or describe the shape with an interface and a runtime validator (zod, valibot).

## Cause 5: mixing number and bigint

`bigint` and `number` can't be combined:

```ts
const a = 10n;
const b = 3;
a * b;                 // TS2365: Operator '*' cannot be applied to types 'bigint' and 'number'
a * BigInt(b);         // ok
Number(a) * b;         // ok if a fits in a double
```

## Cause 6: enums and string enums

Numeric enums are allowed in arithmetic; string enums are not. If an enum has string values, you can't multiply it, so map it to a number first.
