---
error: "Error: Cannot find module @rollup/rollup-linux-x64-gnu"
error_full: |
  Error: Cannot find module @rollup/rollup-linux-x64-gnu. npm has a bug related to optional dependencies (https://github.com/npm/cli/issues/4828). Please try `npm i` again after removing both package-lock.json and node_modules directory.
cat: npm
description: "Rollup (used by Vite, Astro, SvelteKit and others) ships its native code as platform-specific optional packages. The one for your OS/CPU was not installed, usually because the lockfile or node_modules came from a different platform."
tldr: "Delete and reinstall on the machine that runs the build: `rm -rf node_modules package-lock.json && npm install`. In Docker, add `node_modules` to `.dockerignore` and run `npm ci` inside the image; don't install with `--omit=optional` / `--no-optional`."
keywords: cannot find module @rollup/rollup-linux-x64-gnu rollup-linux-x64-musl rollup-darwin-arm64 rollup-win32-x64-msvc npm optional dependencies bug 4828 vite build docker alpine ci package-lock
related: [npm-err-code-ebadplatform, npm-sh-vite-not-found, node-cannot-find-module]
---
## What it means

Rollup 4 uses a native binary. Instead of compiling on install, it lists one package per platform as `optionalDependencies` (`@rollup/rollup-linux-x64-gnu`, `@rollup/rollup-darwin-arm64`, `@rollup/rollup-win32-x64-msvc`, ...). npm installs only the one matching the current machine.

The error means the package for the platform you're running on is missing from `node_modules`. The module name tells you which platform that is: `linux-x64-gnu` is 64-bit Linux with glibc, `linux-x64-musl` is Alpine, `linux-arm64-gnu` is ARM Linux.

## Cause 1: lockfile created on another OS (npm optional-deps bug)

With some npm versions, a `package-lock.json` generated on macOS or Windows doesn't get the Linux optional package installed later (npm issue 4828, linked in the message). That's why it often fails in CI or Docker but works locally.

Fix by regenerating:

```bash
rm -rf node_modules package-lock.json
npm install
```

Commit the new lockfile. If CI still fails, you can add the missing platform package as an explicit optional dependency, pinned to the same version as `rollup` (check it with `npm ls rollup`):

```json
"optionalDependencies": {
  "@rollup/rollup-linux-x64-gnu": "4.x.x"
}
```

Replace `4.x.x` with the exact installed rollup version.

## Cause 2: `node_modules` copied into Docker

`COPY . .` copies your host's `node_modules` (built for macOS/Windows) into a Linux image. Exclude it and install inside the image:

```
# .dockerignore
node_modules
dist
```

```dockerfile
FROM node:20
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build
```

The same applies to bind mounts in `docker compose` for development: mount the source, but keep the container's own `node_modules` with an anonymous volume:

```yaml
volumes:
  - .:/app
  - /app/node_modules
```

## Cause 3: optional dependencies were skipped

Installing with `npm ci --omit=optional`, `--no-optional`, or `optional=false` in `.npmrc` skips the platform package entirely. Remove that flag/setting.

With Yarn or pnpm, check for similar settings (e.g. pnpm `--no-optional`), then reinstall.

## Cause 4: wrong libc or CPU (Alpine, ARM)

On Alpine (`node:*-alpine`), Rollup needs `@rollup/rollup-linux-x64-musl`. If the lockfile or `node_modules` was produced on a glibc system, the musl package is missing. Reinstall inside the Alpine container, or use a Debian-based image (`node:20-slim`).

On Apple Silicon running an x64 Node (Rosetta), or an arm64 Docker image built on an x64 host, the expected package changes. Check what Node reports:

```bash
node -p "process.platform + ' ' + process.arch"
```

## Still failing?

Clear npm's cache and reinstall:

```bash
npm cache verify
rm -rf node_modules package-lock.json
npm install
```

Updating npm (`npm install -g npm@latest`) and Rollup/Vite to current versions also helps, since newer releases handle optional dependencies better.
