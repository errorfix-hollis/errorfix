---
error: "npm ERR! code ELIFECYCLE"
error_full: |
  npm ERR! code ELIFECYCLE
  npm ERR! errno 1
  npm ERR! my-app@1.0.0 start: `node server.js`
  npm ERR! Exit status 1
  npm ERR!
  npm ERR! Failed at the my-app@1.0.0 start script.
cat: npm
description: An npm script exited with an error. ELIFECYCLE itself is not the problem — the real error is printed above it.
tldr: "Scroll up: the real error is in the output *before* the `npm ERR!` lines. Fix that. If it's a dependency problem, reinstall with `rm -rf node_modules && npm install`."
keywords: npm err code elifecycle errno 1 exit status failed at the start script npm run build
related: [node-cannot-find-module, npm-enoent-package-json]
---
## What it means

npm ran one of your `package.json` scripts (here `start`) and the command **exited with a non-zero code**. npm just reports that. Only npm 6 and older print `ELIFECYCLE`. Since npm 7 you just see the script's own output, or ``npm error Lifecycle script `build` failed with error:`` when it ran in a workspace.

## Step 1: find the real error

Look at the lines **above** the `npm ERR!` block. Common ones:

- `Error: Cannot find module ...` → see [Cannot find module](/npm/node-cannot-find-module/)
- `EADDRINUSE` → see [address already in use](/linux/linux-address-already-in-use/)
- `SyntaxError ...` → a bug in your code or an unsupported Node version
- `sh: 1: react-scripts: not found` → dependencies not installed: `npm install`
- `JavaScript heap out of memory` → `NODE_OPTIONS=--max-old-space-size=4096 npm run build`

## Step 2: run the command directly

Copy the command shown after the script name and run it yourself, e.g.:

```bash
node server.js
npx react-scripts build
```

The output is often clearer without npm in between.

## Step 3: reinstall dependencies

```bash
rm -rf node_modules
npm cache verify
npm ci             # or npm install if you have no package-lock.json
```

Only delete `package-lock.json` as a last resort: the next `npm install` can then upgrade every package within its allowed range.

## Step 4: check the Node version

Many projects specify one in `package.json` (`"engines"`) or `.nvmrc`. Check `node -v` and switch with `nvm use` if needed.
