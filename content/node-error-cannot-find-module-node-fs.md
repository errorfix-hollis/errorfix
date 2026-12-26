---
error: "Error: Cannot find module 'node:fs'"
error_full: |
  internal/modules/cjs/loader.js:888
    throw err;
    ^

  Error: Cannot find module 'node:fs'
  Require stack:
  - /app/node_modules/some-package/index.js
cat: npm
description: "Your Node.js version is too old to understand the node: prefix for built-in modules, which current packages use. Upgrade Node (or pin an older package version)."
tldr: "Check `node -v`. `require('node:fs')` needs Node 14.18+ or 16+, and most packages using it need a much newer Node anyway: install the current LTS (`nvm install --lts && nvm use --lts`). If you can't upgrade, pin an older version of the package that triggered it. In browser bundles (webpack `UnhandledSchemeError`), the package is Node-only: don't import it in client code."
keywords: error cannot find module node:fs node:path node:crypto node:process node prefix require old node version upgrade nvm node 14 node 12 unhandledschemeerror reading from node:fs is not handled by plugins webpack
related: [node-cannot-find-module, npm-warn-ebadengine-unsupported-engine, js-nextjs-module-not-found-cant-resolve-fs]
---
## What it means

`node:fs`, `node:path`, `node:crypto` and so on are the built-in modules, imported with the explicit `node:` scheme. Modern packages (and their own dependencies) use this form. Older Node.js versions don't recognize the prefix in `require()` and look for a package literally named `node:fs`, which doesn't exist.

The prefix is supported for `require()` from Node 14.18.0 and 16.0.0. If the error appears, the Node running the code is older than that.

```bash
node -v
which node        # Windows: where node
```

## Fix 1: upgrade Node.js

Even when the prefix is the first thing that fails, the package almost certainly needs a newer Node in other ways too. Install a current LTS release.

With nvm (Linux/macOS):

```bash
nvm install --lts
nvm use --lts
nvm alias default 'lts/*'
```

On Windows use nvm-windows or the installer from nodejs.org. Then reinstall dependencies so native modules are rebuilt:

```bash
rm -rf node_modules
npm ci         # or npm install
```

Check the package's `engines` field to see what it supports:

```bash
npm view <package> engines
```

## Fix 2: the wrong Node is used in CI, Docker or the IDE

You upgraded locally but the error persists in another place:

- **Docker**: the base image is old. Use a current tag, e.g. `FROM node:22-alpine` or `node:lts`.
- **GitHub Actions**: set the version in `actions/setup-node` (`node-version: 22`).
- **VS Code / cron / systemd**: they may use a different `node` on `PATH` than your shell. Print `process.version` in the script or call the full path to the correct binary.
- **`.nvmrc`**: if the project has one, `nvm use` switches to that version; update it if it's outdated.

## Fix 3: you can't upgrade Node

Find which package uses the prefix (the `Require stack` shows the file) and install an older major version of it that still supports your Node. Check its changelog for when it dropped your Node version:

```bash
npm ls <package>
npm install <package>@<older-major>
```

This is a stopgap: old Node versions no longer get security fixes.

## Fix 4: bundling for the browser

Webpack 5 shows a different error for the same import:

```
UnhandledSchemeError: Reading from "node:fs" is not handled by plugins (Unhandled scheme).
```

`fs` and friends don't exist in browsers. The import is coming from server-only code that ended up in a client bundle. Keep that code on the server side (in Next.js, inside server components, API routes or `getServerSideProps`), or replace the package with a browser-compatible one.
