---
error: "TS1192: Module has no default export."
error_full: |
  error TS1192: Module '"./utils"' has no default export.
  error TS1192: Module '"/project/node_modules/some-lib/index"' has no default export.
cat: javascript
description: "You wrote `import x from 'module'`, but the module only has named exports (or is a CommonJS module TypeScript does not treat as having a default). Use a named import or a namespace import, or enable interop for CommonJS packages."
tldr: "Match the import to the export: `import { thing } from './utils'` for `export const thing`, or `import * as utils from './utils'`. For CommonJS packages, set `\"esModuleInterop\": true` (or `\"allowSyntheticDefaultImports\": true`) in tsconfig.json. Or add `export default` to your own module."
keywords: typescript ts1192 module has no default export import default named export export default esModuleInterop allowSyntheticDefaultImports commonjs import star as namespace react vue
related: [js-ts1259-can-only-be-default-imported-using-the-esmoduleinterop-flag, js-ts2305-module-has-no-exported-member, js-requested-module-does-not-provide-an-export-named]
---
## What it means

A default import:

```ts
import utils from './utils';
```

only works if the module has `export default`. TS1192 says the module has no default export, so `utils` would be `undefined` at runtime.

Open the module (or its `.d.ts` file in `node_modules`) and check how it exports things.

## Fix 1: use a named import

If the module looks like this:

```ts
// utils.ts
export const formatDate = (d: Date) => d.toISOString();
export function slugify(s: string) { return s.toLowerCase(); }
```

import by name:

```ts
import { formatDate, slugify } from './utils';
```

Or import everything as a namespace:

```ts
import * as utils from './utils';
utils.formatDate(new Date());
```

Editors can fix this for you: hover the error and pick the quick fix that converts it to a named import.

## Fix 2: add a default export to your own module

If you control the module and want default-import style:

```ts
const formatDate = (d: Date) => d.toISOString();
export default formatDate;
```

Be consistent: in a component library, either every file has `export default` or every file uses named exports. Mixing them is what usually causes TS1192 after refactors.

## Fix 3: CommonJS packages (`module.exports = ...`)

Many npm packages are CommonJS: they set `module.exports = fn`. Strictly speaking, they have no default export. Turn on interop in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "esModuleInterop": true
  }
}
```

`esModuleInterop` also enables `allowSyntheticDefaultImports`, which lets the type checker accept `import express from 'express'`, and makes the emitted code actually work at runtime. If a bundler (Vite, webpack, esbuild) handles the interop and you only need the type check to pass, `"allowSyntheticDefaultImports": true` is enough.

If the package's typings use `export =`, you may see the related [TS1259](/javascript/js-ts1259-can-only-be-default-imported-using-the-esmoduleinterop-flag/) instead; the fix is the same flag.

Without changing config, the namespace form also works for many CommonJS packages:

```ts
import * as moment from 'moment';
```

## Fix 4: the library changed its exports

Libraries sometimes drop the default export in a major version. If an upgrade introduced the error, check the changelog. Example of the change:

```ts
// before
import Thing from 'some-lib';
// after
import { Thing } from 'some-lib';
```
