---
error: "npm WARN ERESOLVE overriding peer dependency"
error_full: |
  npm WARN ERESOLVE overriding peer dependency
  npm WARN While resolving: react-some-widget@2.1.0
  npm WARN Found: react@18.3.1
  npm WARN node_modules/react
  npm WARN   react@"^18.3.1" from the root project
  npm WARN
  npm WARN Could not resolve dependency:
  npm WARN peer react@"^16.8.0 || ^17.0.0" from react-some-widget@2.1.0
  npm WARN node_modules/react-some-widget
  npm WARN   react-some-widget@"^2.1.0" from the root project
cat: npm
description: "A warning, not an error: a package declares a peer dependency range (e.g. React 16-17) that doesn't include the version you have, and npm installed anyway using your version. The install succeeded, but that package may not work with it."
tldr: "Find the package named in `While resolving:` and upgrade it to a version whose peer range includes yours: `npm view react-some-widget peerDependencies` then `npm install react-some-widget@latest`. If it works fine with your version, silence the conflict with `overrides` in package.json. Don't downgrade your main framework just to remove the warning."
keywords: npm warn eresolve overriding peer dependency while resolving found could not resolve dependency peer react conflict npm 7 legacy-peer-deps overrides npm ls warning install
related: [npm-eresolve-unable-to-resolve-dependency-tree, npm-warn-deprecated, npm-warn-ebadengine-unsupported-engine]
---
## What it means

Since npm 7, peer dependencies are installed and checked automatically. When a package's `peerDependencies` range conflicts with what's in your tree, npm either fails with `ERESOLVE unable to resolve dependency tree` or, when the conflict is in a part of the tree it is allowed to override (typically a nested or transitive peer), prints `WARN ERESOLVE overriding peer dependency` and continues.

Read the block like this:

- **While resolving:** the package with the unhappy peer requirement (`react-some-widget@2.1.0`)
- **Found:** what you actually have (`react@18.3.1`)
- **Could not resolve dependency: peer ...** the range that package wants (`^16.8.0 || ^17.0.0`)

`npm install` exits with code 0. The question is only whether that package really works with your version.

## Fix 1: upgrade the package that complains

Often a newer release already supports your version:

```bash
npm view react-some-widget peerDependencies              # latest version's peers
npm view react-some-widget versions --json               # all versions
npm install react-some-widget@latest
```

If the warning mentions a package you didn't install directly, find who pulls it in:

```bash
npm ls react-some-widget
npm explain react-some-widget
```

and upgrade that parent instead.

## Fix 2: it works, keep your version and use overrides

If you've tested that the package works with your version (common for React 18/19 with libraries that never updated their peer range), tell npm explicitly with `overrides` (npm 8.3+):

```json
{
  "overrides": {
    "react-some-widget": {
      "react": "$react"
    }
  }
}
```

`$react` refers to the version spec of `react` in your own `dependencies`, so the two stay in sync. Then reinstall:

```bash
rm -rf node_modules package-lock.json
npm install
```

## Fix 3: replace an unmaintained package

If the package hasn't had a release in years and its peer range stops at an old major, look for a maintained fork or alternative. A warning today often turns into runtime errors (e.g. removed APIs) after your next framework upgrade.

## About --legacy-peer-deps

`npm install --legacy-peer-deps` makes npm ignore peer dependencies the way npm 6 did. It removes the warning, but also stops npm from installing peers you *do* need, and it has to be used on every install (or set in `.npmrc` as `legacy-peer-deps=true`). Treat it as a last resort, and prefer the fixes above.

## When it's an error instead

If npm stops with `npm ERR! code ERESOLVE` / `unable to resolve dependency tree`, the conflict is in your direct dependencies and npm won't guess. See [ERESOLVE unable to resolve dependency tree](/npm/npm-eresolve-unable-to-resolve-dependency-tree/).
