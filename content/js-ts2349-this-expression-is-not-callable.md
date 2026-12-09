---
error: "TS2349: This expression is not callable."
error_full: |
  error TS2349: This expression is not callable.
    Type 'String' has no call signatures.
  error TS2349: This expression is not callable.
    Not all constituents of type 'string | Dispatch<SetStateAction<string>>' are callable.
      Type 'string' has no call signatures.
cat: javascript
description: "You're calling something TypeScript doesn't know to be a function: a value of non-function type, a union where some members are not functions, a namespace import, or a tuple inferred as an array."
tldr: "Read the second line: it names the type that has no call signatures. Return tuples from custom hooks `as const` (`return [value, setValue] as const`), use a default import instead of `import * as x` for callable modules (with `esModuleInterop`), narrow unions with `typeof fn === \"function\"` before calling, and check you didn't shadow a function with a variable."
keywords: typescript ts2349 this expression is not callable has no call signatures not all constituents are callable custom hook as const tuple namespace import esmoduleinterop union of functions
related: [js-ts2322-type-is-not-assignable-to-type, js-ts1259-can-only-be-default-imported-using-the-esmoduleinterop-flag, js-is-not-a-function]
---
## What it means

You wrote `x(...)` and the type of `x` has no call signature. TypeScript adds a second line saying which type is the problem, which is the key to the fix.

## Cause 1: a custom hook returns an array, not a tuple

```ts
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  return [on, () => setOn(v => !v)];   // inferred as (boolean | (() => void))[]
}

const [on, toggle] = useToggle();
toggle();   // TS2349: Not all constituents of type 'boolean | (() => void)' are callable
```

An array literal is inferred as an array of the union of its elements, so every element might be a boolean.

**Fix:** return a readonly tuple, or annotate the return type:

```ts
return [on, () => setOn(v => !v)] as const;
// or
function useToggle(initial = false): [boolean, () => void] { ... }
```

Returning an object (`return { on, toggle }`) also avoids the problem.

## Cause 2: namespace import of a callable module

```ts
import * as express from "express";
const app = express();   // TS2349, with a note about namespace-style imports
```

A namespace object (`import * as`) can't be called per the ES module spec. TypeScript says so in the follow-up message.

**Fix:** use a default import and enable interop in `tsconfig.json`:

```ts
import express from "express";
```

```json
{ "compilerOptions": { "esModuleInterop": true } }
```

Or, in CommonJS projects, `import express = require("express");`.

## Cause 3: union of a function and a non-function

```ts
type Label = string | (() => string);

function render(label: Label) {
  return label();   // TS2349: Type 'string' has no call signatures
}
```

**Fix:** narrow first:

```ts
return typeof label === "function" ? label() : label;
```

## Cause 4: union of functions with incompatible parameters

```ts
type Handler = ((e: MouseEvent) => void) | ((id: number) => void);
declare const h: Handler;
h(1);  // may fail: the arguments must satisfy every member
```

**Fix:** narrow to one member (with a discriminant property), or give the union a single shared signature. Often the better design is one function type with overloads.

## Cause 5: name shadowing or wrong value

The variable you call is not the function you think:

```ts
const format = options.format;   // a string option, shadows the imported format()
format(date);                    // TS2349: Type 'String' has no call signatures
```

Rename the local variable. Same for a property that holds a result instead of a function (`user.getName` vs `user.name`), or calling a Promise (`(await loadFn)()` vs `await loadFn()`).

## Cause 6: wrong type from a declaration file

If the library really is callable at runtime but its `.d.ts` says otherwise, check you're on the matching `@types/...` version, or use the export the types describe (for example `lib.default(...)` or a named export).
