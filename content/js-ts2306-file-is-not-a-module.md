---
error: "TS2306: File is not a module"
error_full: |
  error TS2306: File '/app/src/utils/helpers.ts' is not a module.
  TS2306: File '/app/src/App.vue' is not a module.
cat: javascript
description: "TypeScript treats the imported file as a global script because it has no top-level import or export. Add an export (or export {}), fix the path, or add the right declarations for .vue and other non-TS files."
tldr: "Give the file at least one top-level `export` (e.g. `export function helper() {}` or `export {}`). Check that you are importing the file you think (path, extension, index file). For `.vue` files use vue-tsc/the Vue VS Code extension, or add a `shims-vue.d.ts` with `declare module '*.vue'`."
keywords: typescript ts2306 file is not a module import export script global declare module vue shims d.ts empty file module.exports isolatedmodules
related: [js-ts2307-cannot-find-module-or-its-corresponding-type-declarations, js-ts2305-module-has-no-exported-member, js-ts1192-module-has-no-default-export]
---
## What it means

In TypeScript, a file is a **module** only if it contains a top-level `import` or `export`. Without one it is a **script**: its declarations go into the global scope and it has nothing to import. When you `import ... from "./helpers"` and `helpers.ts` is a script, the compiler reports `TS2306: File '...' is not a module.`

The path in the message is the file TypeScript resolved, so start by opening it.

## Cause 1: the file has no exports

```ts
// helpers.ts (a script)
function formatDate(d: Date) { return d.toISOString(); }
```

Export what you need:

```ts
export function formatDate(d: Date) { return d.toISOString(); }
```

If the file only has side effects or global declarations but you still want to import it, add an empty export:

```ts
export {};
```

## Cause 2: the file is empty or not saved

A new, empty file is a script. Save the file with its exports; some editors show the error until the file is written to disk. Restart the TS server in VS Code (*TypeScript: Restart TS Server*) if the error stays after saving.

## Cause 3: CommonJS syntax in a `.ts` file

`module.exports = ...` is not seen as a module export by TypeScript. Use ES syntax or the TS-specific form:

```ts
export default config;     // ES
export = config;           // CommonJS-style, import with `import config = require("./config")`
```

## Cause 4: wrong file resolved

The import may point to another file than you expect, for example `./utils` resolving to an old `utils.ts` instead of `utils/index.ts`, or to a `.d.ts` that only declares globals. Check what the compiler picks:

```bash
npx tsc --traceResolution | grep helpers
```

Delete stale files, or import the exact path.

## Cause 5: a `.d.ts` that declares globals

A declaration file without top-level import/export describes globals. To make a module declaration, either add exports:

```ts
// types.d.ts
export interface User { id: number }
```

or wrap it in `declare module "name" { ... }` for an external package.

## Cause 6: `.vue` (or other non-TS) files

`tsc` itself cannot read single-file components. Use `vue-tsc` for type checking and the official Vue extension in VS Code. If your setup still needs a shim, add `src/shims-vue.d.ts`:

```ts
declare module "*.vue" {
  import type { DefineComponent } from "vue";
  const component: DefineComponent<{}, {}, any>;
  export default component;
}
```

Make sure the file is covered by `include` in `tsconfig.json`.

The same idea applies to other assets (`*.svg`, `*.css`): declare them with `declare module "*.svg"` in a `.d.ts` file.
