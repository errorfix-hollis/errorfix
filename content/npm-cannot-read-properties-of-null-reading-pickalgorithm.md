---
error: "npm ERR! Cannot read properties of null (reading 'pickAlgorithm')"
error_full: |
  npm ERR! Cannot read properties of null (reading 'pickAlgorithm')

  npm ERR! A complete log of this run can be found in:
  npm ERR!     /home/me/.npm/_logs/2026-11-29T10_12_44_123Z-debug-0.log
cat: npm
description: "An internal npm crash while checking package integrity, most often linked to a bad entry in the npm cache. It's not a bug in your code."
tldr: "Clear the cache and reinstall: `npm cache clean --force`, then `rm -rf node_modules package-lock.json` and `npm install`. If it comes back, update to npm 9 or newer (`npm install -g npm@latest`) and check that no other npm process or a proxy is corrupting downloads."
keywords: npm err cannot read properties of null reading pickalgorithm npm install crash npm cache clean force ssri integrity corrupted cache package-lock node_modules
related: [npm-err-code-eintegrity, npm-err-code-enotempty, npm-eresolve-unable-to-resolve-dependency-tree]
---
## What it means

`pickAlgorithm` is a function in `ssri`, the library npm uses to verify the integrity hashes (`sha512-...`) of downloaded packages. The error means npm expected integrity data for a package and got `null`, then crashed. Stack traces in npm's bug tracker show it failing while npm compares a package with an entry in its local cache (`~/.npm/_cacache`). npm 8 and older crash when that comparison finds no usable hash. npm 9 and newer handle the missing value and fetch the package again. Cleaning the cache fixes it for many people, but on an old npm the error can come back.

## Fix 1: clean the cache

```bash
npm cache clean --force
npm install
```

On Windows (PowerShell) the same commands work. The cache lives in `%LocalAppData%\npm-cache`.

To check the cache without deleting it:

```bash
npm cache verify
```

## Fix 2: reinstall from scratch

If cleaning the cache alone doesn't help, remove the installed tree and lockfile and let npm resolve again:

```bash
rm -rf node_modules package-lock.json
npm cache clean --force
npm install
```

PowerShell:

```powershell
Remove-Item -Recurse -Force node_modules, package-lock.json
npm cache clean --force
npm install
```

Deleting `package-lock.json` can upgrade dependencies within the ranges in `package.json`. Commit the new lockfile and run your tests. If you need to keep the exact versions, try first with only `node_modules` removed and the lockfile kept, then `npm ci`.

## Fix 3: update npm

This is the lasting fix if you're on npm 8 or older. Update npm (or Node, which ships with npm):

```bash
npm -v
npm install -g npm@latest
```

Note that `npm@latest` may require a newer Node; if the install complains, upgrade Node to a current LTS first.

## Fix 4: mixed package managers or lockfile versions

A project with both `yarn.lock`/`pnpm-lock.yaml` and `package-lock.json`, or a lockfile created by a much newer npm than the one you're running, can trip npm up. Use one package manager per project, delete the other lockfiles, and make sure the whole team and CI use similar npm versions (an `engines` field or `.nvmrc` helps).

## Fix 5: something corrupts downloads

If the error comes back after a clean install:

- A corporate proxy or antivirus that rewrites downloads can break integrity data. Check `npm config get registry` and `npm config get proxy`.
- Two npm processes writing the same cache at once (for example parallel CI jobs sharing `~/.npm`) can corrupt it. Give each job its own cache or use `npm ci`.
- A full disk leaves half-written cache entries. Check with `df -h`.

## Read the debug log

The last lines of the log file named in the error show which package npm was processing when it crashed:

```bash
tail -n 50 ~/.npm/_logs/*-debug-0.log
```

If one specific package keeps failing, try installing it alone (`npm install <pkg>`) to confirm.
