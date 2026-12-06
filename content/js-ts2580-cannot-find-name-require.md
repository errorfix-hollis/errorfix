---
error: "TS2580: Cannot find name 'require'. Do you need to install type definitions for node?"
error_full: |
  error TS2580: Cannot find name 'require'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node`.
  error TS2591: Cannot find name 'process'. Do you need to install type definitions for node? Try `npm i --save-dev @types/node` and then add 'node' to the types field in your tsconfig.
cat: javascript
description: "TypeScript doesn't know about Node globals like `require`, `process`, `__dirname` or `Buffer`. They come from `@types/node`, which is either not installed or excluded by the `types` option in tsconfig."
tldr: "Run `npm i -D @types/node`. If your tsconfig has a `\"types\": [...]` array (common in Angular's `tsconfig.app.json`), add `\"node\"` to it. Restart the TS server in your editor afterwards."
keywords: typescript ts2580 ts2591 cannot find name require process buffer __dirname @types/node types tsconfig install type definitions for node
related: [js-ts2304-cannot-find-name, js-ts2307-cannot-find-module-or-its-corresponding-type-declarations, js-require-is-not-defined]
---
## What it means

TypeScript only knows about globals that are declared somewhere. Browser globals come from the `lib` setting (`dom`), but Node globals (`require`, `module`, `process`, `Buffer`, `__dirname`, `global`) are declared in the `@types/node` package. Without it, every use gives:

- **TS2580** – `@types/node` isn't available; install it.
- **TS2591** – same, but TypeScript noticed you have a `types` array, so you also need to list `node` there.

The same issue shows up for `describe`/`it`/`expect` (TS2582 / TS2593) with `@types/jest` or `@types/mocha`.

## Fix 1: install @types/node

```bash
npm i -D @types/node
# yarn add -D @types/node   /   pnpm add -D @types/node
```

Ideally match the major version to the Node you run (`npm i -D @types/node@20` for Node 20) so newer APIs don't show up as available when they aren't.

## Fix 2: add "node" to the types array

When `compilerOptions.types` is set, TypeScript loads *only* those `@types` packages and ignores the rest of `node_modules/@types`:

```json
{
  "compilerOptions": {
    "types": ["node"]
  }
}
```

If you also use Jest: `"types": ["node", "jest"]`. Alternatively delete the `types` option entirely so all installed `@types/*` packages are picked up.

**Angular:** `tsconfig.app.json` ships with `"types": []`. Add `"node"` there (not just in `tsconfig.json`), because the app config overrides the base one.

## Fix 3: the file isn't covered by the tsconfig you think

If you've done the above and the error remains, check which config applies:

```bash
npx tsc --showConfig          # final merged config
npx tsc --listFiles | grep @types/node
```

Look for:

- `include` / `files` patterns that don't cover the failing file (e.g. scripts outside `src/`).
- `tsc somefile.ts` – passing file names on the command line makes `tsc` ignore `tsconfig.json` entirely. Run `tsc -p .` instead.
- Monorepos where the package's own `tsconfig.json` has its own `types` list.

## Fix 4: restart the editor's TS server

VS Code caches type information. After installing types, run **TypeScript: Restart TS Server** from the command palette. Also make sure VS Code uses the workspace TypeScript version (**TypeScript: Select TypeScript Version**).

## Cause 5: browser code using require

If this is front-end code bundled by Vite or similar, `require` won't exist at runtime either. Don't paper over it with `@types/node`; switch to ES imports:

```ts
// instead of: const lodash = require('lodash');
import lodash from 'lodash';
```

Avoid `declare var require: any;` as a fix: it silences the compiler but drops all type checking on what you import.
