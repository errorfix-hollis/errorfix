---
error: "TypeError [ERR_UNKNOWN_FILE_EXTENSION]: Unknown file extension \".ts\""
error_full: |
  TypeError [ERR_UNKNOWN_FILE_EXTENSION]: Unknown file extension ".ts" for /home/me/app/src/index.ts
      at Object.getFileProtocolModuleFormat [as file:] (node:internal/modules/esm/get_format:160:9)
      at defaultGetFormat (node:internal/modules/esm/get_format:203:36)
    code: 'ERR_UNKNOWN_FILE_EXTENSION'
cat: npm
description: "Node's ES module loader was asked to load a .ts file and doesn't know how to treat it. Typically you run ts-node in a project with \"type\": \"module\" in package.json, so the file goes through the ESM loader, which ts-node's default CommonJS hook doesn't cover."
tldr: "Easiest: run TypeScript with tsx instead: `npx tsx src/index.ts`. To keep ts-node in an ESM project, use its ESM loader: `node --loader ts-node/esm src/index.ts`. Or compile first with `npx tsc` and run the .js output with `node`."
keywords: node err_unknown_file_extension unknown file extension .ts ts-node esm type module package.json tsx loader ts-node/esm typescript node run ts file
related: [node-cannot-use-import-statement-outside-a-module, node-err-module-not-found, node-err-require-esm]
---
## What it means

Node itself only executes JavaScript. Tools like ts-node add a hook that compiles `.ts` files on the fly. ts-node's default hook works with Node's **CommonJS** loader. If your `package.json` has:

```json
{ "type": "module" }
```

then `.ts` entry files are loaded through the **ES module** loader, the hook isn't involved, and Node rejects the unknown extension with `ERR_UNKNOWN_FILE_EXTENSION`.

The same error appears for any extension the ESM loader doesn't know (e.g. `.tsx`, `.coffee`) when no loader handles it.

## Fix 1: use tsx

[tsx](https://github.com/privatenumber/tsx) runs TypeScript in both ESM and CommonJS projects with no configuration:

```bash
npm install --save-dev tsx
npx tsx src/index.ts
```

In `package.json` scripts:

```json
{
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "start": "tsx src/index.ts"
  }
}
```

tsx only strips types; it doesn't type-check. Run `npx tsc --noEmit` separately (e.g. in CI) to catch type errors.

## Fix 2: use ts-node's ESM loader

Keep ts-node and register its ESM loader explicitly:

```bash
node --loader ts-node/esm src/index.ts
```

Newer Node versions print an `ExperimentalWarning` about `--loader`; the script still runs. Your `tsconfig.json` needs ESM settings:

```json
{
  "compilerOptions": { "module": "NodeNext", "moduleResolution": "NodeNext" }
}
```

With `NodeNext` module resolution, relative imports must include the extension as it will be after compilation, e.g. `import { x } from "./util.js"` even though the file is `util.ts`.

Older guides add `"ts-node": { "esm": true }` and run the `ts-node` command. That works on Node 18.18, but on Node 18.20, 20 and 22 it still throws this error. Use the `node --loader ts-node/esm` form above, or tsx.

ts-node 10.9.2 also doesn't work with TypeScript 7: it crashes with `Cannot read properties of undefined (reading 'fileExists')`. Stay on TypeScript 5 for ts-node, or use tsx.

## Fix 3: drop `"type": "module"`

If you didn't need native ESM and only added `"type": "module"` to make `import` syntax work, remove it. TypeScript compiles `import` statements to CommonJS when `"module": "CommonJS"` is set in `tsconfig.json`, and plain `ts-node src/index.ts` works again.

## Fix 4: compile, then run JavaScript

For production, don't run `.ts` directly. Build once and run the output:

```bash
npx tsc            # writes JS to outDir, e.g. dist/
node dist/index.js
```

Make sure the `start` script points to the `.js` file in `dist/`, not to `src/index.ts`. Pointing `node` at a `.ts` file is a common cause of this error in Docker images and on hosting platforms.

## Fix 5: Node's built-in type stripping

Recent Node versions can run `.ts` files directly by stripping type annotations. It is on by default from Node 22.18 and 23.6. On Node 22.6 to 22.17 it is behind a flag:

```bash
node --experimental-strip-types src/index.ts
```

It only supports syntax that can be erased (no `enum`, no `namespace` with values, no parameter properties) and doesn't read `tsconfig.json` paths, so tsx is still the more forgiving option.

Check your version with `node -v`.
