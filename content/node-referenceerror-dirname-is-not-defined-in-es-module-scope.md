---
error: "ReferenceError: __dirname is not defined in ES module scope"
error_full: |
  file:///home/me/app/server.js:5
  const publicDir = path.join(__dirname, 'public');
                              ^
  ReferenceError: __dirname is not defined in ES module scope
  This file is being treated as an ES module because it has a '.js' file extension and '/home/me/app/package.json' contains "type": "module". To treat it as a CommonJS script, rename it to use the '.cjs' file extension.
cat: javascript
description: "`__dirname` and `__filename` only exist in CommonJS modules. Your file is running as an ES module (because of `\"type\": \"module\"`, a `.mjs` extension or `import`/`export` syntax), where they are not defined."
tldr: "On Node 20.11+ use `import.meta.dirname` and `import.meta.filename`. On older Node, rebuild them: `import { fileURLToPath } from 'node:url'; import path from 'node:path'; const __filename = fileURLToPath(import.meta.url); const __dirname = path.dirname(__filename);`. Or rename the file to `.cjs` if it should stay CommonJS."
keywords: node __dirname is not defined in es module scope __filename import.meta.url fileURLToPath import.meta.dirname type module mjs esm commonjs
related: [js-require-is-not-defined, node-cannot-use-import-statement-outside-a-module, node-err-require-esm]
---
## What it means

In CommonJS (the old `require()` system) Node wraps every file in a function that receives `exports`, `require`, `module`, `__filename` and `__dirname`. ES modules are not wrapped that way, so those names simply don't exist and any reference throws `ReferenceError`.

Node treats a file as an ES module when:

- the nearest `package.json` has `"type": "module"` and the file ends in `.js`, or
- the file ends in `.mjs`, or
- it's a `.js` file with no `"type"` field in the nearest `package.json`, and it contains `import`/`export` syntax (Node 20.19+ and 22.7+ detect this automatically), or
- the code is passed with `--eval` or stdin and `--input-type=module`.

The same root cause produces `ReferenceError: require is not defined in ES module scope` and `exports is not defined in ES module scope`.

## Fix 1: use import.meta.dirname (Node 20.11+ / 21.2+)

Newer Node versions expose the values directly on `import.meta`:

```js
import path from 'node:path';

const publicDir = path.join(import.meta.dirname, 'public');
console.log(import.meta.filename);   // absolute path of this file
```

Check your version with `node -v`. These properties only exist for `file:` modules.

## Fix 2: rebuild __dirname from import.meta.url (any ESM Node)

`import.meta.url` is a `file://` URL of the current module. Convert it to a path:

```js
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
```

Use `fileURLToPath` rather than `new URL(import.meta.url).pathname`: the latter leaves `%20` escapes in paths with spaces and produces `/C:/...` on Windows.

If you only need to resolve a file next to the module, you can skip `__dirname` entirely:

```js
import { readFile } from 'node:fs/promises';
const data = await readFile(new URL('./data.json', import.meta.url), 'utf8');
```

## Fix 3: keep the file as CommonJS

If the code is written for CommonJS (uses `require`, `module.exports`, `__dirname`), don't run it as ESM:

- rename that one file to `.cjs`, or
- remove `"type": "module"` from `package.json` if the whole project is CommonJS (no file may use `import`/`export` syntax then).

Mixing is fine: `.cjs` files can sit in a `"type": "module"` package.

## Cause 4: TypeScript or a bundler emitting ESM

With `"module": "NodeNext"` (or `"ESNext"`) and `"type": "module"`, `tsc` outputs ES modules, so `__dirname` in your `.ts` source fails at runtime even though it type-checks (because `@types/node` declares it globally). Use `import.meta.dirname` or the `fileURLToPath` pattern in the source.

Bundlers differ: some replace `__dirname` at build time, others leave it alone. If the error appears only in the built output, check your bundler's Node/ESM output settings.

## Cause 5: a dependency uses __dirname

If the stack trace points into `node_modules`, the package is CommonJS code being loaded as ESM, or it ships a broken ESM build. Update the package; if that doesn't help, import its CommonJS entry or report it upstream.
