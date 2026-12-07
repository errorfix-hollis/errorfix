---
error: "npm ERR! code EBADPLATFORM"
error_full: |
  npm ERR! code EBADPLATFORM
  npm ERR! notsup Unsupported platform for fsevents@2.3.3: wanted {"os":"darwin"} (current: {"os":"linux"})
  npm ERR! notsup Valid os:  darwin
  npm ERR! notsup Actual os: linux
cat: npm
description: "A package that declares it only works on certain operating systems or CPUs (via os/cpu in its package.json) was required as a normal dependency on a machine that doesn't match. It should be optional, or not installed at all."
tldr: "Don't depend on platform-specific packages directly. Remove them (`npm uninstall fsevents`) or move them to `optionalDependencies`, then reinstall cleanly: `rm -rf node_modules package-lock.json && npm install`. For esbuild/rollup/swc binaries, depend on the main package (`esbuild`), not `@esbuild/darwin-arm64`."
keywords: npm err code ebadplatform notsup unsupported platform for fsevents wanted os darwin current linux win32 cpu arm64 x64 optionaldependencies esbuild rollup swc docker lockfile
related: [npm-eresolve-unable-to-resolve-dependency-tree, npm-warn-ebadengine-unsupported-engine, npm-err-code-enotempty]
---
## What it means

Packages can restrict where they install with `"os"` and `"cpu"` fields in their `package.json`. `fsevents` (a macOS file-watching API) says `"os": ["darwin"]`; `@esbuild/linux-x64` says Linux and x64. When such a package is an *optional* dependency, npm silently skips it on other platforms. When it's a *required* dependency, npm refuses with `EBADPLATFORM`.

Read the `wanted` vs `current` lines to see which package and what mismatch.

## Cause 1: someone added a platform package directly

Usually a developer on a Mac ran `npm install fsevents` (or on an M1 Mac, `npm install @esbuild/darwin-arm64`), so it landed in `dependencies`. Remove it:

```bash
npm uninstall fsevents
```

If you really need it on macOS, declare it as optional so other platforms skip it:

```json
{
  "optionalDependencies": {
    "fsevents": "^2.3.3"
  }
}
```

For bundler binaries, depend only on the main package (`esbuild`, `rollup`, `@swc/core`, `sharp`); they pull in the right platform package themselves through optional dependencies.

## Cause 2: the lockfile or node_modules came from another OS

Copying `node_modules` from macOS/Windows into a Linux Docker image, or a lockfile written by an old npm version, can lock in the wrong binaries. Never copy `node_modules` into images; add it to `.dockerignore`:

```
node_modules
```

and install inside the container:

```dockerfile
COPY package*.json ./
RUN npm ci
```

If the lockfile itself is broken, regenerate it:

```bash
rm -rf node_modules package-lock.json
npm install
```

A related symptom of the same npm optional-dependency problem is `Error: Cannot find module @rollup/rollup-linux-x64-gnu`; the same clean reinstall fixes it.

## Cause 3: unsupported CPU

`wanted {"cpu":"x64"} (current: {"cpu":"arm64"})` means the package has no build for your architecture (Apple Silicon, ARM servers, Raspberry Pi). Check for a newer version that ships arm64 builds, or run under emulation (e.g. `docker run --platform linux/amd64`).

Check what Node reports:

```bash
node -p "process.platform + ' ' + process.arch"
```

A Node binary running under Rosetta on an M1/M2 Mac reports `x64`, which makes npm pick x64 packages. Install the native arm64 Node build.

## Cause 4: forcing it

`npm install --force` skips the platform check, but the package still won't work on the wrong OS (fsevents can't run on Linux). Only use it if you know the package is never loaded at run time on that platform; fixing the dependency is better.
