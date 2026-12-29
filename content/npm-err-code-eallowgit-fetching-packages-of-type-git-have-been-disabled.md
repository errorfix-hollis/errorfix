---
error: "npm error code EALLOWGIT: Fetching packages of type \"git\" have been disabled"
error_full: |
  npm error code EALLOWGIT
  npm error Fetching packages of type "git" have been disabled
  npm error Refusing to fetch "github:user/repo"

  npm error code EALLOWREMOTE
  npm error Fetching packages of type "remote" have been disabled
  npm error Refusing to fetch "https://example.com/package.tgz"

  npm error Fetching non-root packages of type "git" have been disabled
cat: npm
description: "npm 12 blocks dependencies from git repositories and tarball URLs by default. Allow the ones in your own package.json with allow-git=root or allow-remote=root in .npmrc, or switch to a registry version."
tldr: "npm 12 changed the defaults of `allow-git` and `allow-remote` to `none`. If you trust the dependency, run `npm config set allow-git=root --location=project` (or `allow-remote=root` for tarball URLs) and install again. Use `all` instead of `root` only if the git dependency belongs to another package."
keywords: npm 12 eallowgit eallowremote fetching packages of type git remote have been disabled refusing to fetch allow-git allow-remote npmrc github dependency tarball url non-root
related: [npm-err-enoent-spawn-git, npm-err-code-eunsupportedprotocol, npm-err-code-e404]
---
## What it means

A dependency points at a git repository (`EALLOWGIT`) or a tarball URL (`EALLOWREMOTE`) instead of a registry version. npm 12 refuses to fetch both by default. npm 11 allowed them, so the same project can start failing right after an upgrade, including in CI with `npm ci`.

Check your version and settings:

```bash
npm -v
npm config get allow-git
npm config get allow-remote
```

Both settings accept three values:

| Value | Effect |
|---|---|
| `none` | block all of them (npm 12 default) |
| `root` | allow only those listed in your project's own `package.json` |
| `all` | allow them anywhere in the dependency tree |

## Fix 1: use the registry version

If the package is also published to npm, this is the best fix, because nothing needs to be allowed:

```bash
npm view some-package versions
npm install some-package@1.2.3
```

## Fix 2: allow your own git or URL dependencies

Write the setting to the project's `.npmrc` and commit that file so CI and teammates get it too:

```bash
npm config set allow-git=root --location=project
npm config set allow-remote=root --location=project
```

Only set the one you need. For a single command, pass a flag:

```bash
npm install --allow-git=root github:user/repo
npm install --allow-remote=root https://example.com/package.tgz
```

The flag isn't remembered. A later `npm ci` without it fails again, so use `.npmrc` for anything permanent.

## Fix 3: "Fetching non-root packages of type git"

With `root` set, you may see this variant:

```
npm error Fetching non-root packages of type "git" have been disabled
npm error Refusing to fetch "is-number@github:jonschlinkert/is-number"
```

The git dependency belongs to one of your dependencies, not to you. Force a registry version with `overrides` in `package.json`:

```json
{
  "overrides": {
    "is-number": "7.0.0"
  }
}
```

If the existing lockfile still points to git, delete `node_modules` and `package-lock.json`, then run `npm install`. This re-resolves every dependency, so review the lockfile diff.

If no registry version exists, allow it everywhere with `allow-git=all`. To see which package pulls it in after installing, run `npm explain is-number`.

## Fix 4: EALLOWREMOTE for an ordinary registry package

If the refused URL is a normal package tarball, your lockfile was probably created against a different registry host. Compare:

```bash
npm config get registry
grep '"resolved"' package-lock.json | head
```

npm accepts tarballs from the host of the configured registry. For other hosts, tell npm to rewrite them to your registry:

```bash
npm ci --replace-registry-host=always
```

To make it permanent, add `replace-registry-host=always` to `.npmrc`.

Installing a tarball by its full URL is refused too, even from `registry.npmjs.org`. Use `npm install name@version` instead.

## Fix 5: CI and npx

`npx github:user/repo` is blocked in the same way. Where you can't edit `.npmrc`, use an environment variable:

```bash
npm_config_allow_git=all npm ci
```

Prefer `root` where it works: git dependencies are fetched from repositories the registry doesn't control.
