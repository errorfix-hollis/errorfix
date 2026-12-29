---
error: "npm WARN config global `--global`, `--local` are deprecated. Use `--location=global` instead."
error_full: |
  npm WARN config global `--global`, `--local` are deprecated. Use `--location=global` instead.
cat: npm
description: "npm 8.11.0 and 8.12.0 deprecated -g/--global in favour of --location=global. The warning is harmless, and npm 8.12.1 dropped the deprecation, so upgrading npm removes it."
tldr: "It's only a warning; your command still works. Upgrade npm to make it go away: `npm install -g npm@latest` (or install a current Node.js LTS, which bundles a newer npm). On Windows, if npm itself is too broken to upgrade, reinstall Node.js from the official installer."
keywords: npm warn config global --global --local are deprecated use --location=global instead npm 8 windows npm.cmd warning upgrade npm node lts
related: [npm-warn-deprecated, npm-eacces-permission-denied, npm-warn-ebadengine-unsupported-engine]
---
## What it means

npm 8.11.0 and 8.12.0 (May and June 2022) printed this warning whenever `-g`, `--global` or `--local` was used, recommending `--location=global` / `--location=project` instead. npm 8.12.1 reverted that, so newer versions accept `-g` silently again. Node.js 16.15.1, 16.16.0, 17.9.1 and 18.3.0 shipped with npm 8.11.0.

The warning doesn't stop anything. If your install or command fails, look for the real `npm ERR!` lines further down.

Check your versions:

```bash
node -v
npm -v
```

## Why you see it on every npm command (Windows)

On Windows the `npm.cmd` / `npm` shim that ships with Node.js runs an internal `npm prefix -g` to locate the global install folder. With the affected npm version, that internal call printed the warning, so it appears even for commands where you didn't type `-g`, like `npm -v` or `npm start`.

## Fix 1: upgrade npm

```bash
npm install -g npm@latest
```

Then open a new terminal and check `npm -v`. On Windows, run the terminal as Administrator if npm is installed under `C:\Program Files\nodejs`.

## Fix 2: upgrade Node.js

Every current Node.js LTS ships an npm that doesn't print this warning. Install it with the official installer, or with a version manager:

```bash
nvm install --lts
nvm use --lts
```

(`nvm-windows` uses the same commands.) This also avoids mismatches between an old Node and a very new npm.

## Fix 3: npm is too broken to upgrade itself

If `npm install -g npm@latest` fails on Windows (permission or `EPERM` errors from files in use), close all terminals and editors, then:

1. Uninstall Node.js from *Apps & features*.
2. Delete leftover `C:\Program Files\nodejs` if it still exists.
3. Install the current LTS from nodejs.org.

See also [EPERM: operation not permitted](/npm/npm-eperm-operation-not-permitted/) for file-lock problems during global installs.

## Should I change my scripts to --location=global?

No need. `-g` / `--global` work in all npm versions and are what the docs use. `--location` still exists as a config option, but switching scripts to it gains nothing.
