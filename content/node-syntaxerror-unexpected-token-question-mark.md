---
error: "SyntaxError: Unexpected token '?'"
error_full: |
  /app/node_modules/some-lib/index.js:42
    const timeout = options.timeout ?? 5000;
                                    ^

  SyntaxError: Unexpected token '?'
      at wrapSafe (internal/modules/cjs/loader.js:915:16)
cat: npm
description: "Your Node.js version is too old to parse modern syntax like nullish coalescing (`??`) or optional chaining (`?.`). Node 14 added both; a package (or your code) uses them while you run Node 12 or older."
tldr: "Check `node -v`, then upgrade to a current LTS: `nvm install --lts && nvm use --lts` (or install from nodejs.org / NodeSource). Make sure the shell, IDE, cron job, CI image and Docker base image all use the new Node (`which node`). If you must stay on old Node, pin the dependency to an older version."
keywords: node syntaxerror unexpected token ? nullish coalescing optional chaining ?? ?. old node version node 12 nvm upgrade node lts unexpected token . internal modules cjs loader
related: [npm-warn-ebadengine-unsupported-engine, node-cannot-use-import-statement-outside-a-module, node-err-require-esm]
---
## What it means

`??` (nullish coalescing) and `?.` (optional chaining) are ES2020 syntax. Node.js supports them from version 14. On Node 12 and older the parser doesn't know these tokens and fails before any code runs. Depending on where it trips you see:

- `SyntaxError: Unexpected token '?'` for `a ?? b`
- `SyntaxError: Unexpected token '.'` for `a?.b`
- a similar `SyntaxError` for `a ??= b` on Node 14 (logical assignment needs Node 15+)

The path in the first line tells you whether the syntax is in your code or in `node_modules`. In `node_modules` it means a dependency dropped support for your Node version. The stack frames `internal/modules/cjs/loader.js` are typical of old Node.

## Fix 1: upgrade Node

```bash
node -v
```

With nvm:

```bash
nvm install --lts
nvm use --lts
nvm alias default 'lts/*'
```

On Windows use nvm-windows or the installer from nodejs.org. On Debian/Ubuntu the distro `nodejs` package is often old; use NodeSource or nvm instead of `apt install nodejs`.

After upgrading, reinstall dependencies so native modules are rebuilt:

```bash
rm -rf node_modules
npm ci        # or npm install
```

## Fix 2: the wrong Node is still being used

You upgraded but the error remains. Something runs another binary:

```bash
which -a node
node -v
```

Common culprits:

- **CI**: set the version explicitly, for example `actions/setup-node` with `node-version: 20`.
- **Docker**: the base image pins Node. Change `FROM node:12` to a current tag such as `FROM node:20-alpine`.
- **IDE / systemd / cron**: they don't load your shell's nvm setup and fall back to `/usr/bin/node`. Use an absolute path to the new binary.
- **Elastic Beanstalk, Heroku, Vercel etc.**: set the platform's Node version (often `"engines": { "node": ">=18" }` in `package.json`).

Add an `.nvmrc` so everyone uses the same version:

```bash
node -v > .nvmrc
```

## Fix 3: stay on old Node (temporary)

If you can't upgrade yet, install the last version of the dependency that still supported your Node. Check its changelog or `engines` field:

```bash
npm view some-lib engines
npm install some-lib@<older-version>
```

`npm install` shows `EBADENGINE` warnings for packages that declare a newer Node, which helps you find the culprit.

## Fix 4: browser bundles and old build tools

If the error comes from a bundler (for example webpack 4 reporting `Module parse failed: Unexpected token` on `?.`), the bundler's parser is too old. Upgrade the bundler, or transpile that dependency with Babel. For your own code shipped to old browsers, set a Babel/TypeScript target that rewrites `?.` and `??` (TypeScript does this for any `target` below `ES2020`).
