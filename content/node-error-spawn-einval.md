---
error: "Error: spawn EINVAL"
error_full: |
  node:internal/child_process:421
      throw new ErrnoException(err, 'spawn');
      ^

  Error: spawn EINVAL
      at ChildProcess.spawn (node:internal/child_process:421:11)
      at spawn (node:child_process:761:9)
    errno: -4071,
    code: 'EINVAL',
    syscall: 'spawn'
cat: npm
description: "On Windows, Node.js refuses to spawn `.cmd` and `.bat` files (like `npm.cmd`, `npx.cmd`, `yarn.cmd`) without `shell: true` since the April 2024 security releases. Add the shell option or use cross-spawn."
tldr: "Pass `{ shell: true }` when spawning `.cmd`/`.bat` files on Windows: `spawn('npm.cmd', ['run', 'build'], { shell: true })`. Quote any user-supplied arguments yourself, or use the `cross-spawn` package. If a tool you installed throws it, upgrade that tool."
keywords: node error spawn einval windows child_process spawn cmd bat npm.cmd npx.cmd shell true cve-2024-27980 execfile cross-spawn electron vscode extension
related: [node-error-spawn-enoent, npm-elifecycle, npm-could-not-determine-executable-to-run]
---
## What it means

`EINVAL` means "invalid argument". On Windows it's almost always this: your code (or a tool) calls `child_process.spawn()` / `execFile()` on a batch file (`.cmd` or `.bat`) **without** `shell: true`.

Batch files can't run without `cmd.exe`, and Node used to start them through `cmd.exe` implicitly. That allowed command injection through arguments (CVE-2024-27980), so the security releases of April 2024 (Node 18.20.2, 20.12.2 and 21.7.3, and every later version) throw `EINVAL` instead.

So code that worked for years suddenly fails after a Node upgrade, typically:

```js
const { spawn } = require("node:child_process");
spawn("npm.cmd", ["run", "build"]);   // Error: spawn EINVAL
```

Note: `spawn("npm", ...)` without the extension fails differently on Windows, with `spawn ENOENT`.

## Fix 1: add `shell: true`

```js
const { spawn } = require("node:child_process");

const child = spawn("npm", ["run", "build"], {
  stdio: "inherit",
  shell: true,
});
```

With `shell: true`, the command line is parsed by the shell, so you can also drop the `.cmd` suffix (cmd.exe resolves it). The same applies to `execFile` / `execFileSync` / `spawnSync`.

**Security note:** with a shell, arguments are no longer passed safely as an array. Never put untrusted input into them without escaping. If you only pass fixed strings, this is fine.

## Fix 2: use cross-spawn

The `cross-spawn` package handles Windows batch files and argument escaping for you, with the same API as `spawn`:

```bash
npm install cross-spawn
```

```js
const spawn = require("cross-spawn");
spawn("npm", ["run", "build"], { stdio: "inherit" });
```

This is the most robust option for scripts that must run on Windows, macOS and Linux.

## Fix 3: run Node scripts with node directly

If you're spawning a Node-based CLI through its `.cmd` shim, you can usually avoid batch files entirely by running Node itself:

```js
spawn(process.execPath, ["node_modules/some-cli/bin/cli.js", "--flag"], {
  stdio: "inherit",
});
```

`process.execPath` is the current `node.exe`, which spawns fine without a shell.

## Fix 4: the error comes from a tool, not your code

Build tools, test runners, Electron apps and VS Code extensions hit this too when they spawn `npm.cmd` or similar. Upgrade the tool: most projects shipped fixes in 2024. If you can't upgrade right away, staying on a Node version from before April 2024 hides the error but leaves you on an unpatched Node, so treat it as a short-term workaround only.

## Check which call fails

Run with a stack trace pointing to the caller:

```bash
node --trace-uncaught script.js
```

Then look for `spawn`, `execFile` or `fork` calls naming a `.cmd`/`.bat` file in that code.
