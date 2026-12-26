---
error: "TS2448: Block-scoped variable 'x' used before its declaration."
error_full: |
  error TS2448: Block-scoped variable 'config' used before its declaration.
cat: javascript
description: "TypeScript caught code that reads a let or const variable before the line that declares it, which would throw a ReferenceError at runtime. Move the declaration up or defer the access."
tldr: "Declare the variable before you use it: move `const x = ...` above the first line that reads it. If two values depend on each other, compute them in order or wrap the access in a function that runs later. For classes (TS2449), define the class before code that instantiates it."
keywords: ts2448 block-scoped variable used before its declaration typescript let const temporal dead zone tdz cannot access before initialization ts2449 class used before its declaration ts2454 used before being assigned
related: [js-referenceerror-cannot-access-before-initialization, js-ts2304-cannot-find-name, js-ts2451-cannot-redeclare-block-scoped-variable]
---
## What it means

`let` and `const` are hoisted to the top of their block but stay uninitialized until their declaration line runs (the *temporal dead zone*). Reading them earlier throws `ReferenceError: Cannot access 'x' before initialization` at runtime. TypeScript detects the obvious cases at compile time and reports TS2448.

```ts
console.log(config.port);   // TS2448
const config = { port: 3000 };
```

## Fix 1: move the declaration above its first use

```ts
const config = { port: 3000 };
console.log(config.port);
```

This also applies inside a single declaration that refers to itself:

```ts
const total = total + 1;   // TS2448: 'total' is read while being declared
```

Use a different source value or a separate variable.

## Cause 2: objects whose properties refer to each other

```ts
const theme = {
  primary: "#06c",
  button: { color: theme.primary },   // TS2448
};
```

`theme` doesn't exist yet while its own initializer runs. Pull the shared value out first:

```ts
const primary = "#06c";
const theme = {
  primary,
  button: { color: primary },
};
```

Or use a getter, which is evaluated later:

```ts
const theme = {
  primary: "#06c",
  get button() {
    return { color: this.primary };
  },
};
```

## Cause 3: access that is really deferred

Code inside a function body is fine, because it runs later:

```ts
function start() {
  console.log(config.port);   // OK: runs after config exists
}
const config = { port: 3000 };
start();
```

If TypeScript still flags something like a callback that you know runs later, restructure so the declaration comes first rather than suppressing the error: if the callback ever runs synchronously, it will crash.

## Cause 4: classes used before definition (TS2449)

The class version of the same problem:

```ts
const s = new Service();   // TS2449: Class 'Service' used before its declaration.
class Service {}
```

Classes are not usable before their declaration either. Move the class above, or into its own module and import it.

## Cause 5: circular imports

When module A imports B and B imports A, one of them sees the other's `const` exports before they're initialized. TypeScript usually can't see this, so you get the runtime `ReferenceError` instead. Break the cycle by moving the shared code into a third module that both import.

## Related: TS2454

`TS2454: Variable 'x' is used before being assigned.` is different: the variable is declared (`let x: string;`) but not assigned on every code path. Initialize it at declaration (`let x = "";`) or make sure every branch assigns it.
