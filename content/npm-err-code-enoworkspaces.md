---
error: "npm ERR! code ENOWORKSPACES"
error_full: |
  npm ERR! code ENOWORKSPACES
  npm ERR! This command does not support workspaces.

  npm ERR! A complete log of this run can be found in:
  npm ERR!     /home/me/.npm/_logs/2026-12-24T10_00_00_000Z-debug-0.log
cat: npm
description: "npm detected you're inside an npm workspace (monorepo) and the command you ran, or a tool ran for you, can't work with workspaces. Run it from the root without workspace flags, or turn workspaces off for that one command."
tldr: "Add `--workspaces=false` to the failing command (e.g. `npm config get registry --workspaces=false`), or run it from the repo root without `-w`/`--workspace`. Remove `workspace=`/`workspaces=` lines from `.npmrc`. If Next.js triggers it, upgrade to Next.js 15 or later; updating npm doesn't help."
keywords: npm err code enoworkspaces this command does not support workspaces monorepo npm workspaces next.js next dev npm config get registry workspaces=false npmrc
related: [npm-elifecycle, npm-could-not-determine-executable-to-run, npm-err-code-elsproblems]
---
## What it means

npm workspaces let one root `package.json` manage several packages:

```json
{
  "name": "monorepo",
  "workspaces": ["apps/*", "packages/*"]
}
```

Most commands (`install`, `run`, `exec`, `ls`, `version`, ...) understand workspaces. Some don't, for example commands that act on your npm configuration or account rather than on a package. When npm decides a workspace context is active for such a command, it stops with `ENOWORKSPACES`.

A workspace context becomes active when:

- you pass `-w <name>`, `--workspace` or `--workspaces`;
- a `.npmrc` in the project or home folder sets `workspace=...` or `workspaces=true`;
- you run npm from **inside a workspace folder** (e.g. `apps/web`), where npm automatically treats commands such as `npm config` as targeting that workspace. npm 8 only printed a warning for this; current versions stop with the error.

The last case is why it often appears out of nowhere: a tool runs a plain npm command in the current folder and npm fails.

## Fix 1: turn workspaces off for that command

```bash
npm config get registry --workspaces=false
```

If you typed the command yourself, also drop any `-w`/`--workspace` flag. Running it from the repository root usually works too.

## Fix 2: check .npmrc

```bash
npm config list
cat .npmrc ~/.npmrc 2>/dev/null
```

Remove lines like `workspace=apps/web` or `workspaces=true` that you added to save typing. They apply to every npm command, including ones that don't support workspaces.

## Fix 3: a framework or tool triggers it

Seen most with `next dev` / `next build` inside an npm workspace: Next.js shells out to npm (for example to read the registry setting) and npm refuses. Next.js 15 and later pass `--no-workspaces` to that call, so upgrade Next.js:

```bash
npm install next@latest -w apps/web
```

Updating npm doesn't help: current versions refuse the call too. Neither does `npm run dev -w apps/web` from the root, because the script still runs inside the workspace folder. For another tool, look for a version or option that avoids the npm call.

## Fix 4: use the right command for workspace tasks

| You want | Use |
|---|---|
| Install a dependency into one package | `npm install lodash -w apps/web` |
| Run a script in one package | `npm run build -w apps/web` |
| Run a script in all packages | `npm run test --workspaces --if-present` |
| Run a binary from a package | `npm exec -w apps/web -- eslint .` |

## Still failing?

Open the log file named in the error. The lines just before `ENOWORKSPACES` show the exact command and arguments npm received, which tells you whether a flag, a config file, or another tool caused it.
