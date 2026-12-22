---
error: "pnpm: command not found"
error_full: |
  bash: pnpm: command not found
  zsh: command not found: pnpm
  'pnpm' is not recognized as an internal or external command,
  operable program or batch file.
cat: npm
description: "Your shell can't find the pnpm executable: it isn't installed, or its folder isn't on PATH. Install it with Corepack, npm or the standalone script and fix PATH, with commands for Linux, macOS, Windows, Docker and CI."
tldr: "Install pnpm with `npm install -g pnpm`, or enable it through Corepack: `corepack enable pnpm`. If you used the standalone installer, run `pnpm setup` or add `PNPM_HOME` to PATH and open a new terminal. In Docker add `RUN npm install -g pnpm` (or `RUN corepack enable`) before using pnpm."
keywords: pnpm command not found not recognized internal or external command corepack enable npm install -g pnpm PNPM_HOME path docker github actions
related: [npm-yarn-command-not-found, npm-npx-command-not-found, npm-sh-vite-not-found]
---
## What it means

pnpm is a separate package manager; it is not installed with Node.js by default. The shell searched every folder in `PATH` and found no `pnpm` executable. Either it was never installed, it was installed for another Node version (nvm, fnm, volta), or its install folder is not on `PATH`.

Check what you have:

```bash
node -v
which pnpm        # Windows: where pnpm
echo $PATH
```

## Cause 1: pnpm is not installed

### Fix 1a: npm

```bash
npm install -g pnpm
pnpm -v
```

If this fails with `EACCES`, don't use `sudo`; fix the npm global prefix or use a Node version manager (see the npm EACCES guide).

### Fix 1b: Corepack

Corepack ships with many Node.js versions and installs the package manager version your project asks for in `package.json` (`"packageManager": "pnpm@<version>"`):

```bash
corepack enable pnpm
pnpm -v
```

If `corepack` itself is not found, install it with `npm install -g corepack` or use Fix 1a.

### Fix 1c: standalone installer (no Node needed)

```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

Windows PowerShell:

```powershell
Invoke-WebRequest https://get.pnpm.io/install.ps1 -UseBasicParsing | Invoke-Expression
```

## Cause 2: installed, but not on PATH

The standalone installer puts pnpm in `PNPM_HOME` and edits your shell profile. The change only applies to **new** terminals.

### Fix 2

Open a new terminal, or reload the profile:

```bash
source ~/.bashrc     # or ~/.zshrc
```

`pnpm setup` writes the PATH setup for you. To check the global bin folder of an npm install: `npm prefix -g` (binaries are in its `bin` folder on Linux/macOS, directly in it on Windows). On Windows, restart VS Code or the terminal after installing; already open windows keep the old PATH.

## Cause 3: different Node version (nvm, fnm, volta)

Global packages are per Node version with nvm. After `nvm use 22`, a pnpm installed under Node 20 is gone.

### Fix 3

Install pnpm again for the active version (`npm install -g pnpm`), or use Corepack so it follows the project.

## Cause 4: Docker image

`node:` images include npm but not pnpm, so `RUN pnpm install` fails with `sh: pnpm: not found`.

### Fix 4

```dockerfile
FROM node:22-slim
RUN npm install -g pnpm
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile
```

## Cause 5: CI (GitHub Actions)

Runners have Node but not necessarily pnpm. Use the official action before `setup-node`:

```yaml
- uses: pnpm/action-setup@v4
  with:
    version: 9
- uses: actions/setup-node@v4
  with:
    node-version: 22
    cache: pnpm
- run: pnpm install --frozen-lockfile
```

If `package.json` already has a `packageManager` field, you can omit `version`.
