---
error: "`npm ci` can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync"
error_full: |
  npm ERR! code EUSAGE
  npm ERR!
  npm ERR! `npm ci` can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync. Please update your lock file with `npm install` before continuing.
  npm ERR!
  npm ERR! Missing: lodash@4.17.21 from lock file
  npm ERR! Invalid: lock file's typescript@5.3.3 does not satisfy typescript@5.6.2
cat: npm
description: "npm ci refuses to install because package-lock.json doesn't match package.json: a dependency was added or changed without regenerating the lockfile, or the lockfile was made with different npm settings or version."
tldr: "Run `npm install` locally to update package-lock.json, then commit it: `git add package-lock.json && git commit -m \"update lockfile\"`. If CI uses a different npm major version or `legacy-peer-deps`, make them match (put `legacy-peer-deps=true` in a committed .npmrc if you install with that flag)."
keywords: npm ci can only install packages when your package.json and package-lock.json are in sync eusage missing from lock file invalid lock file does not satisfy update your lock file with npm install ci github actions legacy-peer-deps
related: [npm-eresolve-unable-to-resolve-dependency-tree, npm-warn-old-lockfile, npm-elifecycle]
---
## What it means

`npm ci` installs *exactly* what `package-lock.json` says and never edits it. Before installing, it checks that every dependency in `package.json` is in the lockfile with a version that satisfies the range. If not, it stops. The lines after the message tell you which package is wrong:

- `Missing: foo@1.2.3 from lock file` — `foo` is needed but not in the lockfile.
- `Invalid: lock file's foo@1.0.0 does not satisfy foo@^2.0.0` — the range in `package.json` changed.

## Fix 1: regenerate the lockfile and commit it

The usual cause: someone edited `package.json` by hand (or merged a branch) without running `npm install`.

```bash
npm install
git add package.json package-lock.json
git commit -m "Sync package-lock.json"
```

Then `npm ci` passes locally and in CI. Verify locally with:

```bash
rm -rf node_modules && npm ci
```

## Fix 2: peer dependency setting differs (legacy-peer-deps)

If you run `npm install --legacy-peer-deps` locally, peer dependencies are left out of the lockfile. CI then runs plain `npm ci`, which expects them and reports them as `Missing: ... from lock file`. Make the setting part of the project so every install uses it:

```bash
echo "legacy-peer-deps=true" >> .npmrc
npm install
git add .npmrc package-lock.json
```

Better long-term: resolve the peer conflict (see the ERESOLVE page) and drop the flag.

## Fix 3: different npm versions locally and in CI

npm 6 writes lockfile v1; npm 7+ writes v2/v3 and resolves peer deps differently. A lockfile created by one major version can fail `npm ci` on another. Check both:

```bash
node -v && npm -v
```

Pin the Node version in CI to the one you use (for GitHub Actions, `actions/setup-node` with `node-version`), and optionally add `engines` to `package.json`. Then regenerate the lockfile with that version.

## Fix 4: merge conflict resolved badly

After a merge, `package-lock.json` may contain one side's entries only. Don't hand-edit it. Take one side and let npm rebuild:

```bash
git checkout --theirs package-lock.json    # or --ours
npm install
git add package-lock.json
```

## Fix 5: workspaces / monorepo

In npm workspaces there is one lockfile at the root. Running `npm install` inside a package folder can create a stray `package-lock.json` there, while the root one goes stale. Delete the nested lockfile, run `npm install` from the root, and commit the root lockfile.

## Fix 6: the lockfile isn't committed or is ignored

Check that `package-lock.json` isn't in `.gitignore` and actually exists in the repo:

```bash
git ls-files package-lock.json
```

Without a lockfile, `npm ci` fails with a different message telling you a lockfile is required; commit one.

## Should I use npm install in CI instead?

`npm install` in CI hides the problem: it silently updates the lockfile on the CI machine, so builds become non-reproducible. Keep `npm ci` and fix the lockfile.
