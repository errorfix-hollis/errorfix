---
error: "ReferenceError: regeneratorRuntime is not defined"
error_full: |
  Uncaught ReferenceError: regeneratorRuntime is not defined
      at eval (index.js:12)
cat: javascript
description: "Babel compiled your `async` functions or generators down to ES5 using the regenerator transform, and the generated code expects a global `regeneratorRuntime` helper that was never loaded."
tldr: "Upgrade Babel (`npm i -D @babel/core@7 @babel/preset-env@7`; since 7.18 the helper is inlined), or stop transpiling async for modern targets (`targets: 'defaults'` or `{ node: 'current' }` for Jest), or add `@babel/plugin-transform-runtime` + `@babel/runtime`, or `import 'regenerator-runtime/runtime'` at your entry point."
keywords: referenceerror regeneratorruntime is not defined babel async await generator preset-env transform-runtime regenerator-runtime jest webpack parcel
related: [js-referenceerror-is-not-defined, js-syntaxerror-await-is-only-valid-in-async-functions, js-require-is-not-defined]
---
## What it means

Old browsers didn't support `async`/`await` or `function*`. When Babel targets them, it rewrites those functions into a state machine that calls `regeneratorRuntime.mark(...)` and `regeneratorRuntime.wrap(...)`. Those functions come from the `regenerator-runtime` package. If nothing loads it, the compiled code crashes the first time an async function is defined or called.

So there are two ways out: provide the runtime, or don't transform async functions at all.

## Fix 1: upgrade Babel

Babel 7.18 started inlining the regenerator runtime helper into the compiled output, so the global is no longer needed. If your lockfile pins an older Babel:

```bash
npm i -D @babel/core@7 @babel/preset-env@7
npm ls @babel/core   # make sure only one, recent copy is used
```

This stays on Babel 7, so your config keeps working. `@latest` now installs Babel 8, a major upgrade that needs Node 22.18+ or 24.11+.

This is often enough on its own for projects that hit this error after years without dependency updates.

## Fix 2: target modern environments

Almost every browser in use and every supported Node version runs `async`/`await` natively. Tell `@babel/preset-env` so, and it will leave async code alone:

```json
// babel.config.json
{
  "presets": [
    ["@babel/preset-env", { "targets": "defaults" }]
  ]
}
```

Or set a `browserslist` in `package.json`:

```json
"browserslist": ["defaults", "not ie 11"]
```

For **Jest** (where this error is very common, because `babel-jest` uses your Babel config), target the Node version running the tests:

```js
// babel.config.js
module.exports = {
  presets: [['@babel/preset-env', { targets: { node: 'current' } }]],
};
```

## Fix 3: use `@babel/plugin-transform-runtime`

This makes Babel import helpers from `@babel/runtime` instead of relying on globals. Good for libraries, because it doesn't pollute the global scope:

```bash
npm i -D @babel/plugin-transform-runtime
npm i @babel/runtime
```

```json
{
  "presets": ["@babel/preset-env"],
  "plugins": ["@babel/plugin-transform-runtime"]
}
```

Note `@babel/runtime` is a normal dependency, not a dev dependency: the compiled code imports it at runtime.

## Fix 4: load the runtime yourself

If you really do need to support very old browsers, load the runtime once, before any other code, at your entry point:

```bash
npm i regenerator-runtime
```

```js
// src/index.js — first line
import 'regenerator-runtime/runtime';
```

With webpack you can also put it first in `entry: ['regenerator-runtime/runtime', './src/index.js']`.

The old `@babel/polyfill` package is deprecated; use `core-js` (with `useBuiltIns: 'usage'` in preset-env) plus `regenerator-runtime` instead if you need full polyfilling.

## Check what Babel is doing

```bash
npx babel src/file.js | grep -E '(^|[^_])regeneratorRuntime\.'
```

(Needs `@babel/cli`. A `_regeneratorRuntime` with a leading underscore is the inlined or imported helper and is fine.) If the output still uses the bare `regeneratorRuntime.mark(...)`, your upgrade, target or plugin change isn't being applied — check for a second config file (`.babelrc` vs `babel.config.js`) or a framework preset that overrides targets.
