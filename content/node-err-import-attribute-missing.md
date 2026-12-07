---
error: "TypeError [ERR_IMPORT_ATTRIBUTE_MISSING]: Module needs an import attribute of \"type: json\""
error_full: |
  TypeError [ERR_IMPORT_ATTRIBUTE_MISSING]: Module "file:///home/me/app/config.json" needs an import attribute of "type: json"
      at validateAttributes (node:internal/modules/esm/assert:88:15)
cat: javascript
description: "In an ES module, Node only imports JSON files when the import says it's JSON with an import attribute. Older Node versions report the same thing as ERR_IMPORT_ASSERTION_TYPE_MISSING."
tldr: "Add the attribute: `import config from './config.json' with { type: 'json' };`. Replace old `assert { type: 'json' }` with `with`, because Node 22+ dropped `assert`. Alternatives that work everywhere: `JSON.parse(await readFile(new URL('./config.json', import.meta.url), 'utf8'))` or `createRequire(import.meta.url)('./config.json')`."
keywords: node err_import_attribute_missing needs an import attribute of type json err_import_assertion_type_missing needs an import assertion of type json import with type json assert esm json import createrequire typescript resolvejsonmodule
related: [node-cannot-use-import-statement-outside-a-module, node-err-unknown-file-extension-ts, node-err-module-not-found]
---
## What it means

In CommonJS, `require("./config.json")` just works. In ES modules (`.mjs` files or `"type": "module"` in package.json), Node requires you to state that the file is JSON, so a module never gets executed as code when you expected data:

```js
import config from "./config.json";   // throws ERR_IMPORT_ATTRIBUTE_MISSING
```

On older Node versions (16/17-20) the same situation is reported as:

```
TypeError [ERR_IMPORT_ASSERTION_TYPE_MISSING]: Module "file:///.../config.json" needs an import assertion of type "json"
```

## Fix 1: add `with { type: "json" }`

```js
import config from "./config.json" with { type: "json" };
console.log(config.port);
```

Dynamic import:

```js
const { default: config } = await import("./config.json", { with: { type: "json" } });
```

JSON modules only have a default export, so `import { port } from "./config.json" with { type: "json" }` fails; import the default and destructure.

## Fix 2: replace `assert` with `with`

Code from 2022-2023 used the older syntax:

```js
import config from "./config.json" assert { type: "json" };
```

Node 22 removed support for `assert` and throws a `SyntaxError: Unexpected identifier 'assert'`. Switch to `with`; recent Node 18 and Node 20 releases also accept `with`, so the same code runs on all current versions. Check yours with `node -v`.

## Fix 3: read the file instead

Works on every Node version and avoids caching (useful when the JSON changes at run time):

```js
import { readFile } from "node:fs/promises";

const config = JSON.parse(
  await readFile(new URL("./config.json", import.meta.url), "utf8")
);
```

`new URL(..., import.meta.url)` resolves relative to the module file, not the current working directory.

Or use `require` from inside ESM:

```js
import { createRequire } from "node:module";
const require = createRequire(import.meta.url);
const config = require("./config.json");
```

## Cause 4: TypeScript and bundlers

TypeScript emits the attribute as you wrote it. You need `"resolveJsonModule": true` in tsconfig.json to import JSON at all, and a `module` setting that understands import attributes (`"module": "nodenext"` or `"esnext"`). If TypeScript complains about the `with` syntax, upgrade TypeScript (5.3 added import attributes).

Bundlers (Vite, webpack, esbuild) handle JSON imports themselves, so the error usually appears only when running the code directly with Node, e.g. a script, a test runner using native ESM, or `node dist/index.js` after `tsc`.

## Cause 5: a dependency does the import

If the stack trace points into `node_modules`, the package was written for a different Node version. Upgrade the package, or use the Node version it supports (`engines` in its package.json).
