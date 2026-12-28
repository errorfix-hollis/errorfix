---
error: "yarn: command not found"
error_full: |
  bash: yarn: command not found
  'yarn' is not recognized as an internal or external command, operable program or batch file.
  zsh: command not found: yarn
cat: npm
description: "Yarn isn't installed (it doesn't come with Node.js), or it's installed somewhere that isn't on your PATH. Enable it through Corepack or install it with npm."
tldr: "Run `corepack enable` (Node 16.9 to 24, which bundle Corepack) and then `yarn --version`. If `corepack` isn't available, `npm install -g corepack` first, or simply `npm install -g yarn`. Open a new terminal afterwards. On Ubuntu don't `apt install yarn` from the default repos: that package is the unrelated cmdtest tool."
keywords: yarn command not found not recognized internal or external command corepack enable npm install -g yarn path windows mac ubuntu cmdtest there are no scenarios yarn berry packageManager
related: [npm-npx-command-not-found, npm-eacces-permission-denied, linux-command-not-found]
---
## What it means

Node.js ships `node` and `npm`, but not `yarn`. The shell searched every directory in `$PATH` (or `%PATH%` on Windows) and didn't find a `yarn` executable.

## Fix 1: Corepack (recommended)

Corepack is a shim manager for Yarn and pnpm that was bundled with Node.js from 16.9 (and 14.19) through the 24.x line:

```bash
corepack enable
yarn --version
```

If the project's `package.json` has `"packageManager": "yarn@4.x.x"`, Corepack automatically downloads and uses that exact version.

`corepack: command not found` means your Node build doesn't include it (Node 25 and later don't bundle it). Install it from npm:

```bash
npm install -g corepack
corepack enable
```

If `corepack enable` fails with `EACCES` (Node installed system-wide), run it with `sudo`, or use a user-level Node install via nvm.

## Fix 2: install with npm

```bash
npm install -g yarn
yarn --version
```

This installs Yarn 1 (Classic). Projects on Yarn 2+ (Berry) still work: Yarn 1 sees the `yarnPath` in `.yarnrc.yml` and hands off to the project's own release.

## Fix 3: it's installed but not on PATH

Find where npm puts global binaries:

```bash
npm config get prefix
# e.g. /home/me/.npm-global -> binaries in /home/me/.npm-global/bin
# Windows: C:\Users\me\AppData\Roaming\npm
```

Add that `bin` directory (on Windows the prefix folder itself) to PATH:

```bash
echo 'export PATH="$(npm config get prefix)/bin:$PATH"' >> ~/.bashrc   # or ~/.zshrc
source ~/.bashrc
```

On Windows, add the folder under System Properties -> Environment Variables -> Path, then **open a new terminal** (and restart VS Code, which keeps the old environment).

With nvm, global packages are per Node version: after `nvm use 20` you may need `corepack enable` or `npm install -g yarn` again.

## Cause 4: Ubuntu/Debian installed the wrong "yarn"

The `cmdtest` package provides a different program also called `yarn`. If `yarn install` prints `ERROR: There are no scenarios; must have at least one.`, that's what you have:

```bash
sudo apt remove cmdtest
corepack enable        # or npm install -g yarn
```

## Cause 5: CI and Docker images

Official `node` Docker images include Yarn 1, but slim/alpine variants and custom images may not. In a Dockerfile:

```dockerfile
FROM node:20-alpine
RUN corepack enable
```

In GitHub Actions, `actions/setup-node` with `cache: yarn` expects Yarn to exist; add a `corepack enable` step before it if needed.

## Alternative

You don't strictly need Yarn: `npx yarn install` runs it without a global install, and most projects can be installed with `npm install` (the lockfile won't be used, though).
