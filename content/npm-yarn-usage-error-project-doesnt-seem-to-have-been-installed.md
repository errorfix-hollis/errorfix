---
error: "Usage Error: The project in package.json doesn't seem to have been installed - running an install there might help"
error_full: |
  Usage Error: The project in /home/me/app/package.json doesn't seem to have been installed - running an install there might help
cat: npm
description: "Yarn 2+ (Berry) can't find install state for the project, either because `yarn install` was never run with this Yarn version or because a stray yarn.lock/package.json in a parent folder made Yarn pick the wrong project root."
tldr: "Run `yarn install` in the folder from the message. If the path points to a parent folder (e.g. your home directory), a stray `package.json` or `yarn.lock` there is hijacking the project root: remove it, or run `touch yarn.lock` in your real project to make it its own root. Check `yarn --version` matches the project's `packageManager` field."
keywords: yarn usage error the project doesn't seem to have been installed running an install there might help yarn berry yarn 2 yarn 3 yarn 4 pnp yarn.lock packagemanager corepack
related: [npm-yarn-command-not-found, npm-err-missing-script-start, npm-sh-vite-not-found]
---
## What it means

This message comes from Yarn 2 and newer ("Berry"; Yarn 1 never prints it). Before running scripts or binaries (`yarn dev`, `yarn run build`, `yarn jest`), Yarn looks for its install state (`.yarn/install-state.gz`, plus `.pnp.cjs` in Plug'n'Play mode) for the *project root*. If that state is missing, it stops with this error.

The key detail is the path in the message. Yarn finds the project root by walking up directories looking for a `yarn.lock` (or a workspace root), so the path is not always the folder you're in.

```bash
yarn --version
pwd
```

## Cause 1: dependencies were never installed (with this Yarn)

Fresh clone, deleted `.yarn` folder, or you previously installed with npm or Yarn 1. Just install:

```bash
yarn install
```

Then rerun your command.

## Cause 2: a stray package.json / yarn.lock in a parent folder

If the message names a folder *above* your project, for example `/home/me/package.json`, Yarn has decided your home directory is the project. This often happens after running `yarn add` or `yarn init` by accident outside any project.

Check:

```bash
ls ~/package.json ~/yarn.lock ~/.yarnrc.yml 2>/dev/null
```

If those files are leftovers, remove them (look inside first, they might be real):

```bash
rm ~/package.json ~/yarn.lock
rm -rf ~/.yarn ~/.pnp.cjs ~/.pnp.loader.mjs
```

Alternatively, mark your real project as its own root by creating an empty lockfile there, then install:

```bash
cd ~/projects/app
touch yarn.lock
yarn install
```

## Cause 3: wrong Yarn version

A project pins its Yarn version in `package.json`:

```json
"packageManager": "yarn@4.5.0"
```

If a globally installed Yarn is used instead, its install state may not match. Use Corepack (bundled with Node since 16.9; if `corepack` is missing on your Node version, `npm install -g corepack`) so the pinned version runs automatically:

```bash
corepack enable
yarn --version      # should now match packageManager
yarn install
```

A project still on Yarn 1 (no `packageManager` field, no `.yarnrc.yml`) shouldn't be run with Berry. Use `corepack use yarn@1` or install Yarn 1, or deliberately migrate with `yarn set version stable` and commit the changes.

## Cause 4: CI or Docker didn't run install in that directory

In Dockerfiles make sure the install and the run happen in the same `WORKDIR`, and that `.yarnrc.yml` and `.yarn/releases` (if used) are copied before `yarn install`:

```dockerfile
WORKDIR /app
COPY package.json yarn.lock .yarnrc.yml ./
COPY .yarn ./.yarn
RUN corepack enable && yarn install --immutable
COPY . .
RUN yarn build
```

In a monorepo, run `yarn install` at the workspace root, not inside a package folder.
