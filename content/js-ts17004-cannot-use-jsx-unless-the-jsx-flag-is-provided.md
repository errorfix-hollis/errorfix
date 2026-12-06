---
error: "TS17004: Cannot use JSX unless the '--jsx' flag is provided."
error_full: |
  src/App.tsx:5:5 - error TS17004: Cannot use JSX unless the '--jsx' flag is provided.

  5     <div className="app">
        ~~~~~~~~~~~~~~~~~~~~~
cat: javascript
description: "TypeScript found JSX in a `.tsx` file but the `jsx` compiler option isn't set for that file, usually because the tsconfig is missing the option, isn't being used, or doesn't include the file."
tldr: "Add `\"jsx\": \"react-jsx\"` to `compilerOptions` in tsconfig.json (`\"preserve\"` for Next.js), make sure the file is in `include`, run `tsc -p .` instead of `tsc file.tsx`, and restart the TS server in your editor."
keywords: typescript ts17004 cannot use jsx unless the --jsx flag is provided tsconfig jsx react-jsx preserve tsx vscode restart ts server
related: [js-ts2786-cannot-be-used-as-a-jsx-component, js-ts7016-could-not-find-a-declaration-file-for-module, js-ts2307-cannot-find-module-or-its-corresponding-type-declarations]
---
## What it means

TypeScript only parses JSX when the `jsx` compiler option tells it how to handle it. If no tsconfig applies to the file, or the one that applies has no `jsx` setting, every JSX element produces TS17004.

## Fix 1: set the jsx option

```json
{
  "compilerOptions": {
    "jsx": "react-jsx"
  },
  "include": ["src"]
}
```

Common values:

| Value | Use it for |
|---|---|
| `react-jsx` | React 17+ with the automatic runtime (no `import React` needed). Default in Vite React templates. |
| `react-jsxdev` | Same, development build. |
| `react` | Classic runtime: compiles to `React.createElement`, so `React` must be in scope. |
| `preserve` | Leave JSX for another tool (Next.js, Babel, esbuild) to transform. |

Next.js sets `"jsx": "preserve"` itself when you run `next dev`, so don't fight it there.

For Preact or other libraries, also set `jsxImportSource` (e.g. `"jsxImportSource": "preact"`).

## Fix 2: the editor uses a different tsconfig (or none)

If `tsc` builds fine but VS Code shows the error, the editor is using another config for that file:

- Vite projects have `tsconfig.json` with `references` to `tsconfig.app.json` and `tsconfig.node.json`. The `jsx` option must be in `tsconfig.app.json`, and that file's `include` must cover your component.
- A file outside every `include` falls back to default settings, which have no `jsx`. Move it into `src/` or widen `include`.
- Run **TypeScript: Restart TS Server** after editing configs; VS Code can keep stale settings.
- Run **TypeScript: Select TypeScript Version → Use Workspace Version** so the editor's TypeScript matches the project's. Old global versions don't know `react-jsx` (added in TypeScript 4.1).

## Fix 3: don't pass file names to tsc

```bash
npx tsc src/App.tsx      # ignores tsconfig.json, so no jsx option
npx tsc -p .             # uses tsconfig.json
npx tsc --noEmit         # type-check the project
```

When files are given on the command line, `tsc` ignores `tsconfig.json` completely. If you must, pass the flag: `npx tsc --jsx react-jsx src/App.tsx`.

## Fix 4: check the merged config

`extends` can hide where options come from:

```bash
npx tsc --showConfig
```

If `jsx` is missing from the output, the base config you extend doesn't set it and you need to add it locally.

## Cause 5: JSX in a .ts file

JSX is only allowed in `.tsx` files. In a `.ts` file TypeScript reports syntax errors instead. Rename the file to `.tsx`. Note that in `.tsx` the old `<Type>value` cast syntax is not allowed; use `value as Type`.
