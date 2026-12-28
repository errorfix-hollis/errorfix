---
error: "npm ERR! code EEXIST"
error_full: |
  npm ERR! code EEXIST
  npm ERR! path /usr/local/bin/yarn
  npm ERR! EEXIST: file already exists
  npm ERR! File exists: /usr/local/bin/yarn
  npm ERR! Remove the existing file and try again, or run npm
  npm ERR! with --force to overwrite files recklessly.
cat: npm
description: "npm wanted to create a file or folder that already exists. Usually a global install's binary collides with one installed another way (Corepack, Homebrew, an older install), or the npm cache is in a broken state."
tldr: "For a global bin collision, find who owns the existing file (`ls -l /usr/local/bin/yarn`), remove it or uninstall the other copy, then reinstall (or add `--force` if you're sure). For EEXIST inside the npm cache (`_cacache`), run `npm cache verify`, and if that doesn't help `npm cache clean --force`."
keywords: npm err code eexist file already exists global install bin yarn pnpm corepack homebrew npm cache _cacache mkdir windows force
related: [npm-eacces-permission-denied, npm-err-code-enotempty, npm-yarn-command-not-found]
---
## What it means

`EEXIST` is the OS error "file already exists". npm refuses to overwrite files it didn't create. Look at the `path` line: it tells you which of the two common cases you have. (npm 10+ prints `npm error code EEXIST` instead of `npm ERR!`; the fixes are the same.)

## Cause 1: global bin already exists (yarn, pnpm, typescript...)

`npm install -g yarn` creates a link like `/usr/local/bin/yarn`. If that file already exists from another installer, npm stops. Typical owners:

- **Corepack** (bundled with Node 16.9 to 24): `corepack enable` creates `yarn` and `pnpm` shims.
- **Homebrew**: `brew install yarn`.
- A previous Node install or version manager.

Find out what's there:

```bash
ls -l "$(npm prefix -g)/bin/yarn"     # on Linux/macOS
which -a yarn
```

Then pick one source and remove the others:

```bash
# you want Corepack's yarn: don't install yarn globally with npm at all
corepack enable

# you want npm's global yarn: remove the other one first
corepack disable yarn        # or: brew uninstall yarn
npm install -g yarn
```

If the existing file is a leftover link to a deleted install, you can overwrite it:

```bash
npm install -g yarn --force
```

`--force` overwrites without checking, so only use it when you know the old file is junk.

On Windows the path is like `C:\Users\you\AppData\Roaming\npm\yarn.cmd`; delete the `yarn`, `yarn.cmd` and `yarn.ps1` files there and retry.

## Cause 2: EEXIST inside the npm cache

```
npm ERR! EEXIST: file already exists, mkdir 'C:\Users\you\AppData\Local\npm-cache\_cacache\content-v2\...'
```

The cache was interrupted mid-write or is being written by two npm processes at once (parallel CI jobs, an IDE running npm in the background). Check and repair it:

```bash
npm cache verify
```

If the error persists, wipe it (safe; npm re-downloads what it needs):

```bash
npm cache clean --force
```

In CI with parallel jobs, give each job its own cache directory: `npm ci --cache .npm`.

On Windows, antivirus or indexing can hold files in the cache. Close editors and terminals running npm and retry, or set a cache folder outside synced/scanned locations: `npm config set cache D:\npm-cache`.

## Cause 3: a file where a folder should be (or vice versa)

If `path` points inside your project (for example `node_modules/.bin/something`), a previous install was interrupted:

```bash
rm -rf node_modules
npm ci          # or npm install if you have no lockfile
```

## Don't use sudo to "fix" it

Running `sudo npm install -g` can leave root-owned files that cause `EEXIST` and `EACCES` later. Use a Node version manager (nvm, fnm, Volta) or set a user-level global prefix instead. See [npm EACCES permission denied](/npm/npm-eacces-permission-denied/).
