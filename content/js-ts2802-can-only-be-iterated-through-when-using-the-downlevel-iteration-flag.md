---
error: "TS2802: Type can only be iterated through when using the '--downlevelIteration' flag or with a '--target' of 'es2015' or higher."
error_full: |
  error TS2802: Type 'Set<string>' can only be iterated through when using the '--downlevelIteration' flag or with a '--target' of 'es2015' or higher.
  error TS2802: Type 'Map<string, number>' can only be iterated through when using the '--downlevelIteration' flag or with a '--target' of 'es2015' or higher.
cat: javascript
description: "You used for...of or spread on a Set, Map, string iterator or generator while tsconfig targets ES5 (or ES3). TypeScript can only compile that for old targets if downlevelIteration is on."
tldr: "Set `\"target\": \"es2015\"` or newer (e.g. `\"es2020\"`) in tsconfig.json `compilerOptions`. If you really must emit ES5, add `\"downlevelIteration\": true` instead. Make sure the tsconfig you edit is the one actually used (`npx tsc --showConfig`)."
keywords: typescript ts2802 can only be iterated through downlevelIteration target es2015 set map spread for of tsconfig es5 iterator Array.from
related: [js-ts2304-cannot-find-name, js-typeerror-is-not-iterable, js-ts2339-property-does-not-exist-on-type]
---
## What it means

With `target: "es5"` TypeScript rewrites `for...of` and spread (`[...x]`) as plain index loops over arrays. That rewrite doesn't work for `Set`, `Map`, generators or other iterables, so TypeScript refuses to compile them unless you opt into the slower, spec-correct `downlevelIteration` emit:

```ts
const tags = new Set(["a", "b"]);
const arr = [...tags];          // TS2802 when target is es5
for (const [k, v] of new Map()) {} // TS2802
```

If no `target` is set at all, older TypeScript versions default to ES3/ES5, so a bare `tsc file.ts` can show this error too.

## Fix 1: raise the target (recommended)

Every current browser and Node version supports ES2015+, so emitting ES5 is rarely needed:

```json
{
  "compilerOptions": {
    "target": "es2020",
    "lib": ["es2020", "dom"]
  }
}
```

Any target of `es2015`/`es6` or higher removes the error, and the output is smaller and faster than downlevel iteration.

## Fix 2: keep ES5 and enable downlevelIteration

If you have to ship ES5 (very old embedded browsers, some legacy toolchains):

```json
{
  "compilerOptions": {
    "target": "es5",
    "downlevelIteration": true,
    "lib": ["es2015", "dom"]
  }
}
```

At runtime the code still needs `Symbol.iterator`, `Set` and `Map`, so on genuinely old engines you need polyfills as well. Adding `"importHelpers": true` with the `tslib` package avoids inlining the iteration helpers into every file.

## Fix 3: convert without iteration syntax

For a one-off you can avoid spread/`for...of` on the iterable:

```ts
const arr = Array.from(tags);           // instead of [...tags]
tags.forEach((t) => console.log(t));    // instead of for...of
map.forEach((value, key) => { /* ... */ });
```

`Array.from` needs `lib` to include `es2015` (or `es2015.core`) for type checking, otherwise you get *Property 'from' does not exist*.

## Cause: the wrong tsconfig is being used

You changed `target`, but the error remains. Common reasons:

- **You passed a file name to tsc.** `npx tsc src/index.ts` ignores `tsconfig.json` completely and uses defaults. Run `npx tsc` (or `npx tsc -p tsconfig.json`) instead.
- **A different config extends or overrides it**, e.g. `tsconfig.app.json`, `tsconfig.build.json` or a `ts-node` section. Check the final merged settings:

```bash
npx tsc --showConfig | grep -i -E 'target|downlevel'
```

- **Your editor uses its own TypeScript version** or hasn't reloaded. In VS Code run *TypeScript: Restart TS Server*.
- **ts-jest / ts-node** may point to a separate tsconfig. Check their `tsconfig` option.

## Bundlers

With Vite, esbuild or SWC the build itself usually ignores TS type errors, but `tsc --noEmit` in your lint/CI step still reads `target` from tsconfig, so set it there as well. The bundler's own output target (e.g. Vite's `build.target`) is configured separately.
