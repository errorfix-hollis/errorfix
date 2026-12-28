---
error: "npm ERR! code EUNSUPPORTEDPROTOCOL"
error_full: |
  npm ERR! code EUNSUPPORTEDPROTOCOL
  npm ERR! Unsupported URL Type "workspace:": workspace:*
  npm error code EUNSUPPORTEDPROTOCOL
  npm error Unsupported URL Type "link:": link:../shared
cat: npm
description: "A dependency in package.json uses a protocol npm does not understand, almost always workspace:, link:, catalog: or patch: from pnpm or Yarn. Fix it by using the package manager the repo was made for, or by rewriting the spec for npm."
tldr: "The repo is meant for pnpm or Yarn. Check `packageManager` in package.json or the lockfile (`pnpm-lock.yaml`, `yarn.lock`), then run `corepack enable` and `pnpm install` / `yarn install`. To stay on npm, replace `\"workspace:*\"` with `\"*\"` (npm links local workspace packages) and `\"link:../x\"` with `\"file:../x\"`."
keywords: npm err code eunsupportedprotocol unsupported url type workspace link catalog patch pnpm yarn berry monorepo workspaces corepack packagemanager file protocol
related: [npm-err-code-enoworkspaces, npm-pnpm-command-not-found, npm-yarn-command-not-found]
---
## What it means

npm reads every dependency spec in `package.json` and decides how to fetch it: a version range, a tag, a git URL, `file:`, `npm:` alias, or a tarball URL. A spec starting with any other `something:` prefix makes npm stop with `EUNSUPPORTEDPROTOCOL`.

The prefixes behind this error come from other package managers:

| Spec | Used by |
|------|---------|
| `workspace:*`, `workspace:^` | pnpm, Yarn 2+ |
| `link:../pkg` | pnpm, Yarn |
| `catalog:` | pnpm |
| `patch:` | Yarn 2+ |
| `portal:` | Yarn 2+ |

So the project was set up for pnpm or Yarn and you ran `npm install` (or a tool ran it for you).

## Fix 1: use the project's package manager

Find out which one:

```bash
grep packageManager package.json
ls pnpm-lock.yaml yarn.lock package-lock.json 2>/dev/null
```

Then install with it. Corepack (bundled with Node 16.9 to 24, a separate install from Node 25) installs the exact version named in `packageManager`:

```bash
corepack enable
pnpm install       # if pnpm-lock.yaml
yarn install       # if yarn.lock
```

If `corepack` is missing, install it with `npm install -g corepack`, or install the manager directly: `npm install -g pnpm`.

Also use it for scripts: `pnpm dev`, `pnpm --filter web build`, not `npm run` inside a pnpm workspace.

## Fix 2: convert the specs for npm workspaces

If you want npm, declare the workspaces in the root `package.json`:

```json
{
  "workspaces": ["packages/*", "apps/*"]
}
```

Then change the internal dependencies:

```json
// before
"@acme/ui": "workspace:*"
// after
"@acme/ui": "*"
```

npm links a workspace package into `node_modules` when its version satisfies the range, so `"*"` (or the exact version) works. Replace `link:` with `file:`:

```json
"shared": "file:../shared"
```

`catalog:` entries must be replaced with the real version ranges from `pnpm-workspace.yaml`. Then delete the old lockfile and `node_modules` and run `npm install`.

## Fix 3: a published package contains `workspace:`

If the error names a dependency inside `node_modules` (not your own `package.json`), the package was published without its `workspace:` specs being rewritten. pnpm and Yarn replace them on `pnpm publish` / `yarn npm publish`, but `npm publish` does not. Upgrade or downgrade to a fixed version of that package, and report it to the maintainer. Publishing your own monorepo packages: use `pnpm publish` or `yarn npm publish`.

## Fix 4: CI or Docker uses npm by accident

A Dockerfile or CI step running `npm ci` on a pnpm repo hits this too. Use:

```dockerfile
RUN corepack enable && pnpm install --frozen-lockfile
```
