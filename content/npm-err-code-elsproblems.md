---
error: "npm ERR! code ELSPROBLEMS"
error_full: |
  npm ERR! code ELSPROBLEMS
  npm ERR! invalid: react@17.0.2 /app/node_modules/react
  npm ERR! missing: lodash@^4.17.21, required by my-app@1.0.0
  npm ERR! extraneous: left-pad@1.3.0 /app/node_modules/left-pad
cat: npm
description: "`npm ls` (also run by some tools and CI checks) found problems in the installed dependency tree: packages that are missing, installed at a version that doesn't satisfy package.json (invalid), or not listed at all (extraneous)."
tldr: "Make node_modules match package.json and the lockfile: run `npm install` (or `npm ci` for a clean install), then `npm prune` to remove extraneous packages. For `invalid` peer dependencies, install a compatible version or upgrade the package that requires it. Re-check with `npm ls`."
keywords: npm err code elsproblems npm error npm ls invalid missing extraneous peer dependency prune ci dependency tree node_modules
related: [npm-eresolve-unable-to-resolve-dependency-tree, npm-ci-can-only-install-packages-when-package-json-and-package-lock-json-are-in-sync, npm-warn-eresolve-overriding-peer-dependency]
---
## What it means

`npm ls` prints your dependency tree and exits with an error when the tree is not consistent. Recent npm versions print the prefix `npm error` instead of `npm ERR!`; the code is the same. Each line tells you the kind of problem:

- `missing:` declared in a `package.json` but not installed
- `invalid:` installed, but the version doesn't satisfy the range that requires it (often a **peer dependency**)
- `extraneous:` installed in `node_modules` but not declared anywhere. On its own this doesn't make `npm ls` fail; it is only listed along with the other problems

You'll see this after running `npm ls` / `npm list` yourself, or from scripts and tools that call it to inspect your project. The install itself may have looked fine.

## Fix 1: missing packages

`node_modules` is out of date, typically after pulling changes or switching branches:

```bash
npm install
npm ls
```

For a guaranteed clean state matching the lockfile:

```bash
rm -rf node_modules
npm ci
```

## Fix 2: extraneous packages

Something was installed without `--save`, or removed from `package.json` by hand:

```bash
npm prune
```

If you actually need the package, add it properly: `npm install left-pad`.

## Fix 3: invalid versions

Read the line carefully. For example:

```
npm ERR! invalid: react@17.0.2 /app/node_modules/react
```

Find out who wants which version:

```bash
npm ls react
npm explain react
```

Then either:

- install the version range that dependents need: `npm install react@18`
- or upgrade the dependent package to a release that supports your version: `npm install some-lib@latest`

If the package was installed with `--legacy-peer-deps` or `--force`, npm skipped peer checks and `npm ls` reports the mismatch afterwards. That is often harmless in practice, but it's a real version conflict; fix it with one of the options above where you can.

## Fix 4: lockfile and package.json disagree

If `package.json` was edited by hand, regenerate the lockfile:

```bash
npm install
git diff package-lock.json
```

Commit both files together.

## Fix 5: only check what matters

`npm ls` checks the whole tree. To check just your direct dependencies, or production ones only:

```bash
npm ls --depth=0
npm ls --omit=dev
```

`npm ls` returns a non-zero exit code for missing or invalid packages, so a CI step that runs it will fail. Fix the tree instead of ignoring the exit code, or limit the check as above.
