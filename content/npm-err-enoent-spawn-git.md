---
error: "npm error code ENOENT, npm error syscall spawn git"
error_full: |
  npm error code ENOENT
  npm error syscall spawn git
  npm error path git
  npm error errno -2
  npm error enoent An unknown git error occurred
  npm error enoent This is related to npm not being able to find a file.
cat: npm
description: "One of your dependencies is installed from a Git repository, and npm can't find the git program. Install Git and make sure it's on the PATH, or replace the Git dependency with a registry version or tarball."
tldr: "Install Git, then open a new terminal: `sudo apt install git` (Debian/Ubuntu), `apk add --no-cache git` (Alpine), `brew install git` (macOS), `winget install --id Git.Git -e --source winget` (Windows). In a Dockerfile based on `node:alpine` or `node:slim`, install it before `npm ci`."
keywords: npm error enoent syscall spawn git path git errno -2 -4058 an unknown git error occurred install git docker node alpine slim windows path github dependency
related: [npm-enoent-package-json, node-error-spawn-enoent, npm-err-code-e404]
---
## What it means

`spawn git` means npm tried to run the program `git`. `ENOENT` means the operating system couldn't find it. Despite the wording, no file in your project is missing, and deleting `node_modules` won't help.

npm needs Git only for dependencies that come from a repository:

```json
"dependencies": {
  "cors": "github:expressjs/cors#v2.8.5",
  "my-lib": "git+https://github.com/me/my-lib.git"
}
```

Check whether Git is available in the same terminal:

```bash
git --version
```

## Fix 1: install Git

```bash
sudo apt update && sudo apt install git   # Debian, Ubuntu
sudo dnf install git                      # Fedora, RHEL
brew install git                          # macOS with Homebrew
xcode-select --install                    # macOS, Apple's command line tools
```

On Windows:

```powershell
winget install --id Git.Git -e --source winget
```

Open a new terminal afterwards, and restart your editor if you use its built-in terminal. Running programs keep the old `PATH`.

## Fix 2: Docker images without Git

The `slim` and `alpine` variants of the official Node image don't include Git. Install it before npm runs:

```dockerfile
FROM node:24-alpine
RUN apk add --no-cache git
WORKDIR /app
COPY package*.json ./
RUN npm ci
```

For `slim`:

```dockerfile
FROM node:24-slim
RUN apt-get update \
 && apt-get install -y --no-install-recommends git ca-certificates \
 && rm -rf /var/lib/apt/lists/*
```

To keep the final image small, install the packages in a build stage and copy `node_modules` into a clean stage with the same base image.

## Fix 3: Git is installed, but npm doesn't find it

If `git --version` works in your terminal but the install fails in an IDE, a service or a CI job, that process has a different `PATH`. Find the location and add its folder there:

```bash
which git          # Linux, macOS
where.exe git      # Windows
```

You can also give npm the full path:

```bash
npm config set git "/usr/bin/git"
```

If someone set this to a wrong path earlier, remove it with `npm config delete git`.

## Fix 4: remove the need for Git

First find out which package it is. It may be a dependency of a dependency:

```bash
grep -n "git+" package-lock.json
npm explain cors
```

If the package is published on npm, use the normal version:

```bash
npm install cors
```

If you need a specific tag from GitHub, a tarball URL works without Git (on npm 12, see `allow-remote` below):

```bash
npm install https://github.com/expressjs/cors/archive/refs/tags/v2.8.5.tar.gz
```

Commit the updated `package.json` and `package-lock.json`.

## npm 12: `EALLOWGIT` or `EALLOWREMOTE`

npm 12 blocks both kinds of dependency by default, so installing Git may lead to this next:

```
npm error code EALLOWGIT
npm error Fetching packages of type "git" have been disabled
```

If you trust the repository, allow what your own `package.json` lists, in the project's `.npmrc`:

```ini
allow-git=root
```

For tarball URLs the setting is `allow-remote=root`. Use `all` instead of `root` if the Git dependency belongs to one of your dependencies.

## After installing Git: a new error?

If npm now reports `Permission denied (publickey)` or an authentication failure, Git is found, but it can't read the repository. For a private repository, set up an SSH key or a token on that machine. For a public one, write the dependency with `git+https://` instead of `git+ssh://` so no login is needed.
