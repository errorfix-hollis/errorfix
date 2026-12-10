---
error: "Error: ENOENT: no such file or directory, open"
error_full: |
  node:internal/fs/utils:351
      throw err;
      ^

  Error: ENOENT: no such file or directory, open './config.json'
      at Object.openSync (node:fs:596:3)
      at Object.readFileSync (node:fs:464:35) {
    errno: -2,
    syscall: 'open',
    code: 'ENOENT',
    path: './config.json'
  }
cat: npm
description: "Node tried to open, read, stat or scan a path that doesn't exist. Most often a relative path is resolved against the current working directory instead of the script's folder."
tldr: "Build paths from the script's location, not the CWD: `path.join(__dirname, 'config.json')` (CommonJS) or `new URL('./config.json', import.meta.url)` (ESM). Print `process.cwd()` and the `path` from the error to see what Node actually looked for. Create missing directories with `fs.mkdirSync(dir, { recursive: true })`."
keywords: node error enoent no such file or directory open readfilesync scandir stat mkdir lstat __dirname process.cwd relative path import.meta.url fs
related: [node-cannot-find-module, node-error-spawn-enoent, npm-enoent-package-json]
---
## What it means

`ENOENT` ("Error NO ENTry") is the operating system saying the path doesn't exist. The `syscall` and `path` fields tell you what failed:

- `open` - reading or writing a file (`readFile`, `writeFile`, `createReadStream`)
- `scandir` - `readdir` on a missing directory
- `stat` / `lstat` - checking a path
- `mkdir` - a parent directory is missing
- `spawn` - a program wasn't found (see [spawn ENOENT](/npm/node-error-spawn-enoent/))

## Cause 1: relative path resolved from the wrong directory

`fs` resolves relative paths against `process.cwd()` (where you ran `node`), **not** against the file that contains the code:

```bash
cd ~/app && node src/index.js   # './config.json' -> ~/app/config.json
cd ~/app/src && node index.js   # './config.json' -> ~/app/src/config.json
```

Fix, CommonJS:

```js
const path = require("path");
const fs = require("fs");
const config = JSON.parse(fs.readFileSync(path.join(__dirname, "config.json"), "utf8"));
```

Fix, ES modules (`__dirname` doesn't exist there):

```js
import { readFileSync } from "node:fs";
const config = JSON.parse(readFileSync(new URL("./config.json", import.meta.url), "utf8"));
```

Node 20.11+ also provides `import.meta.dirname`.

## Cause 2: the parent directory doesn't exist

`writeFile` won't create folders:

```js
const fs = require("fs");
fs.mkdirSync("logs/2026", { recursive: true });
fs.writeFileSync("logs/2026/app.log", "started\n");
```

## Cause 3: file not included in the build or container

Works locally, fails after build/deploy? The file wasn't copied:

- TypeScript `tsc` only emits `.ts` files; JSON/templates stay in `src/`. Copy them in a build step, or reference them relative to the project root.
- Bundlers (webpack, esbuild) change `__dirname`; import JSON directly or copy assets.
- Docker: check `COPY` lines and `.dockerignore`; run `docker run --rm -it image ls -la /app`.
- Serverless: add the file to the package's include list.

## Cause 4: wrong case or typo

Linux filesystems are case-sensitive; Windows and macOS (by default) are not. `Config.json` vs `config.json` works on your laptop and fails in CI. Print what's actually there:

```js
console.log(process.cwd(), fs.readdirSync(path.dirname(target)));
```

## Cause 5: Windows paths and escaping

In JS strings a backslash starts an escape: `"C:\new\file.txt"` contains a newline. Use forward slashes, `String.raw`, or `path.join`:

```js
path.join("C:", "data", "file.txt");
```

## Handle it gracefully

If a missing file is expected (optional config, cache), catch this specific code:

```js
try {
  return JSON.parse(fs.readFileSync(file, "utf8"));
} catch (err) {
  if (err.code === "ENOENT") return {};
  throw err;
}
```

Avoid checking `fs.existsSync()` and then opening; the file can disappear between the two calls.
