---
error: "TS2550: Property does not exist on type. Do you need to change your target library? Try changing the 'lib' compiler option to 'es2017' or later."
error_full: |
  error TS2550: Property 'includes' does not exist on type 'string[]'. Do you need to change your target library? Try changing the 'lib' compiler option to 'es2016' or later.
  error TS2550: Property 'replaceAll' does not exist on type 'string'. Do you need to change your target library? Try changing the 'lib' compiler option to 'es2021' or later.
cat: javascript
description: "You used a built-in method (includes, entries, flat, replaceAll, at...) that TypeScript's selected lib files don't declare. The method exists at runtime, but your tsconfig tells the compiler you're on an older JavaScript version."
tldr: "Raise `lib` (or `target`) in tsconfig.json to at least the version named in the message, e.g. `\"lib\": [\"es2022\", \"dom\"]` or `\"target\": \"es2022\"`. Run `npx tsc` without a file name so tsconfig is used, and restart the TS server in your editor."
keywords: typescript ts2550 do you need to change your target library lib compiler option es2017 es2019 es2021 es2022 includes replaceAll flat flatMap Object.entries Object.fromEntries at tsconfig target
related: [js-ts2339-property-does-not-exist-on-type, js-ts2304-cannot-find-name, js-ts2802-can-only-be-iterated-through-when-using-the-downlevel-iteration-flag]
---
## What it means

TypeScript knows which built-ins exist from its `lib.*.d.ts` files. Which ones are loaded is controlled by `compilerOptions.lib`, or, if `lib` isn't set, by `target`. If you call a method added in a later ECMAScript edition than your lib, TypeScript reports TS2550 and tells you the minimum `lib` you need.

Typical methods and the lib that declares them:

| Method | Minimum lib |
|---|---|
| `Array.prototype.includes` | `es2016` |
| `Object.entries`, `Object.values`, `String.prototype.padStart` | `es2017` |
| `Array.prototype.flat`, `flatMap`, `Object.fromEntries` | `es2019` |
| `String.prototype.matchAll`, `Promise.allSettled` | `es2020` |
| `String.prototype.replaceAll`, `Promise.any` | `es2021` |
| `Array.prototype.at`, `Object.hasOwn` | `es2022` |

The message always names the exact one, so you don't need to memorise this.

## Fix 1: set lib (or target) high enough

```json
{
  "compilerOptions": {
    "target": "es2022",
    "lib": ["es2022", "dom", "dom.iterable"]
  }
}
```

Notes:

- If you set `lib` explicitly, it **replaces** the default list. Forgetting `"dom"` then causes `Cannot find name 'document'` / `'window'`.
- For a Node-only project, leave out `"dom"` and install `@types/node`.
- Setting only `target` also works, since the default `lib` follows the target.

## Fix 2: make sure the config is applied

If you edited tsconfig and the error is still there:

```bash
npx tsc --showConfig | grep -A5 '"lib"'
```

- `npx tsc src/file.ts` (with a file name) **ignores** tsconfig.json. Use `npx tsc` or `npx tsc -p tsconfig.json`.
- Projects with several configs (`tsconfig.app.json`, `tsconfig.node.json`, `tsconfig.spec.json`) may have `lib` set in a different file than the one you edited.
- In VS Code, run *TypeScript: Restart TS Server* after changing tsconfig.

## Fix 3: your runtime really is older

`lib` only changes type checking. It does not add polyfills. If you raise `lib` to `es2021` but run on an engine without `replaceAll`, you get a runtime `TypeError: ... is not a function` instead. Either:

- check that your target browsers/Node version support the method (all current versions support everything in the table above), or
- add a polyfill (e.g. `core-js`) and keep the higher `lib`, or
- use an older equivalent:

```ts
str.split("a").join("b");          // instead of str.replaceAll("a", "b")
arr.indexOf(x) !== -1;              // instead of arr.includes(x)
arr[arr.length - 1];                // instead of arr.at(-1)
```

## Related codes

TS2583 (*Cannot find name 'Map'... Do you need to change your target library?*) is the same problem for a global name rather than a property; the fix is identical. If the message instead suggests installing type definitions (`@types/node`), see the TS2304/TS2580 pages.
