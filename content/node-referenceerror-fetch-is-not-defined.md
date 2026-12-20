---
error: "ReferenceError: fetch is not defined"
error_full: |
  const res = await fetch('https://api.example.com/data');
              ^
  ReferenceError: fetch is not defined
cat: npm
description: "The global `fetch()` function doesn't exist in the environment running your code. In Node.js it's only available by default from Node 18; older Node versions, and some test environments such as Jest's jsdom, don't provide it."
tldr: "Check `node -v` and upgrade to Node 18 or newer (`nvm install --lts && nvm use --lts`). If you can't upgrade, install a polyfill: `npm install node-fetch@2` for CommonJS (`const fetch = require('node-fetch')`) or `node-fetch` v3 for ES modules (`import fetch from 'node-fetch'`)."
keywords: node referenceerror fetch is not defined node 18 node-fetch nvm upgrade jest jsdom global fetch polyfill undici commonjs require
related: [node-typeerror-fetch-failed, npm-warn-ebadengine-unsupported-engine, js-referenceerror-is-not-defined]
---
## What it means

Browsers have always had `fetch`. Node.js got a global `fetch` (built on undici) behind a flag in Node 17.5 and enabled by default in **Node 18**. On anything older, `fetch` is simply an undefined identifier.

Check which Node actually runs your code (it may differ from your terminal's in IDEs, cron, CI or Docker):

```bash
node -v
which node
```

## Fix 1: upgrade Node (recommended)

With nvm:

```bash
nvm install --lts
nvm use --lts
node -v
```

In Docker, use a current base image (`FROM node:22-alpine` instead of `node:16`). In CI, update the version in `actions/setup-node` or equivalent. In `package.json` you can declare it so others get a warning:

```json
"engines": { "node": ">=18" }
```

## Fix 2: polyfill with node-fetch

If you're stuck on an old Node, install `node-fetch`. Version 3 is ESM-only, so pick the version by module system.

CommonJS (`require`):

```bash
npm install node-fetch@2
```

```js
const fetch = require('node-fetch');
```

ES modules (`"type": "module"` or `.mjs`):

```bash
npm install node-fetch
```

```js
import fetch from 'node-fetch';
```

Requiring `node-fetch` v3 from CommonJS gives `ERR_REQUIRE_ESM`; that's why v2 is used above.

## Fix 3: Jest tests

Jest's `jsdom` environment doesn't provide `fetch`, even on new Node versions. Options:

- Mock it, which is usually what you want in unit tests:

```js
global.fetch = jest.fn(() =>
  Promise.resolve({ ok: true, json: () => Promise.resolve({ id: 1 }) })
);
```

- Run tests that need real fetch in the `node` environment (`testEnvironment: 'node'` in the Jest config, or a `@jest-environment node` docblock at the top of the test file).

## Fix 4: server-side code in frameworks

Old versions of some SSR frameworks ran on Node versions without fetch. Upgrading Node usually fixes it; otherwise use the polyfill from Fix 2 or the framework's own HTTP utilities.

## TypeScript: "Cannot find name 'fetch'"

That's a type error, not a runtime one. Make sure `@types/node` is version 18 or newer, or add `"dom"` to `lib` in `tsconfig.json` if the code also runs in browsers.

## After it works

If `fetch` exists but calls fail with `TypeError: fetch failed`, it's a network/DNS/TLS issue; see [TypeError: fetch failed](/npm/node-typeerror-fetch-failed/).
