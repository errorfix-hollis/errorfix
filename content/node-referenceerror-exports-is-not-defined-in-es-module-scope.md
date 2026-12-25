---
error: "ReferenceError: exports is not defined in ES module scope"
error_full: |
  ReferenceError: exports is not defined in ES module scope
  This file is being treated as an ES module because it has a '.js' file extension and '/app/package.json' contains "type": "module". To treat it as a CommonJS script, rename it to use the '.cjs' file extension.
  Uncaught ReferenceError: exports is not defined
cat: javascript
description: "Node is running a file as an ES module, but the code (often TypeScript output) uses CommonJS exports or module.exports. Learn the three ways to make module format and code agree: change tsconfig, package.json type, or the file extension."
tldr: "Make the code and the module type agree. If the file uses `exports`/`module.exports`, rename it to `.cjs` or remove `\"type\": \"module\"` from package.json. If it is TypeScript output, set `\"module\": \"NodeNext\"` (and `\"moduleResolution\": \"NodeNext\"`) in tsconfig.json so tsc emits ESM, then rebuild. In the browser, compile to ES modules (`\"module\": \"ES2020\"`) and load with `<script type=\"module\">`."
keywords: node referenceerror exports is not defined in es module scope module.exports type module package.json cjs typescript tsconfig module commonjs nodenext esm browser uncaught referenceerror exports
related: [node-referenceerror-dirname-is-not-defined-in-es-module-scope, js-require-is-not-defined, node-cannot-use-import-statement-outside-a-module]
---
## What it means

Node has two module systems. **CommonJS** gives every file `require`, `module`, `exports`, `__dirname`. **ES modules** (ESM) use `import`/`export` and do not define those variables. Node treats a file as ESM when it ends in `.mjs`, or ends in `.js` and the nearest `package.json` has `"type": "module"`.

The error means the file is being loaded as ESM, but its code assigns to `exports` (CommonJS). The message tells you which `package.json` caused it.

## Cause 1: TypeScript emits CommonJS into a `"type": "module"` package

The classic case. Compiled output starts with:

```js
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
```

That means `tsconfig.json` has `"module": "commonjs"` while `package.json` says `"type": "module"`. Pick one:

**Emit ESM** (recommended for new projects):

```json
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "dist"
  }
}
```

With `NodeNext`, relative imports need the `.js` extension in your TS source: `import { x } from "./util.js"`. Delete `dist/` and rebuild.

**Or stay CommonJS:** remove `"type": "module"` from `package.json`.

## Cause 2: a hand-written CommonJS file inside an ESM package

Config files are the usual suspects (`.eslintrc.js`, `postcss.config.js`, `tailwind.config.js`, `jest.config.js`) using `module.exports = {...}`.

Either rename the file to `.cjs`:

```bash
mv postcss.config.js postcss.config.cjs
```

or rewrite it as ESM:

```js
// before
module.exports = { plugins: {} };
// after
export default { plugins: {} };
```

Check that the tool supports the `.cjs` name or ESM config; most current tools do.

## Cause 3: running TypeScript directly with a loader

With `ts-node`, `tsx` or similar in an ESM package, the same mismatch can happen if `tsconfig.json` says `commonjs`. Set `module` to `NodeNext` as in Fix 1, or use `.cts`/`.mts` extensions to force a format per file.

## Cause 4: in the browser (`Uncaught ReferenceError: exports is not defined`)

Browsers have no `exports` at all. You loaded tsc or Babel output compiled to CommonJS straight into a `<script>` tag. Either use a bundler (Vite, webpack, esbuild), or compile to ES modules and load them as modules:

```json
{ "compilerOptions": { "module": "ES2020", "target": "ES2020" } }
```

```html
<script type="module" src="dist/main.js"></script>
```

For Babel, make sure `@babel/preset-env` has `modules: false` when a bundler handles modules.

## Related variables

The same mismatch produces `require is not defined in ES module scope`, `module is not defined in ES module scope` and `__dirname is not defined in ES module scope`. In ESM use `import` instead of `require`, `export` instead of `module.exports`, and `import.meta.url` (or `import.meta.dirname` on recent Node) instead of `__dirname`.
