---
error: "go: command not found"
error_full: |
  bash: go: command not found
  zsh: command not found: go
  'go' is not recognized as an internal or external command, operable program or batch file.
cat: go
description: "Go isn't installed, or its bin directory isn't on your PATH. The official tarball installs to /usr/local/go/bin, which is not on PATH by default."
tldr: "Install Go from go.dev/dl, e.g. `sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.X.Y.linux-amd64.tar.gz`, then add `export PATH=$PATH:/usr/local/go/bin` to `~/.profile` (or `~/.zshrc`) and open a new shell. Check with `go version`. For tools you installed with `go install`, also add `$(go env GOPATH)/bin` to PATH."
keywords: go command not found bash go command not found zsh go is not recognized golang install path /usr/local/go/bin GOPATH bin go install gopls not found
related: [go-cannot-find-main-module, linux-command-not-found, python-command-not-found]
---
## What it means

Your shell searched every directory in `$PATH` for an executable named `go` and found none. Either Go isn't installed, or it is installed somewhere that isn't on `PATH`.

Check quickly:

```bash
ls /usr/local/go/bin/go     # official tarball location
echo $PATH
```

If that file exists, skip to Fix 2.

## Fix 1: install Go

**Official tarball (Linux)** — gives the current version. Download the archive for your OS/architecture from go.dev/dl, then:

```bash
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.X.Y.linux-amd64.tar.gz   # use the file you downloaded
```

Removing the old `/usr/local/go` first matters: extracting over an existing install can leave a broken mix of versions.

**Package managers** (versions may lag behind the latest release):

```bash
sudo apt install golang-go          # Debian/Ubuntu
sudo dnf install golang             # Fedora
sudo snap install go --classic      # snap
brew install go                     # macOS
```

**Windows:** run the `.msi` installer from go.dev/dl. It adds Go to `PATH`; close and reopen your terminal (and VS Code) afterwards.

## Fix 2: add Go to PATH

For the tarball install, add this to `~/.profile` (bash) or `~/.zshrc` (zsh):

```bash
export PATH=$PATH:/usr/local/go/bin
```

Reload and verify:

```bash
source ~/.profile
go version
```

`~/.profile` is read by login shells; if a new terminal still can't find `go`, put the line in `~/.bashrc` as well, or log out and back in.

## Fix 3: `gopls`, `dlv`, `air` etc. not found after `go install`

`go install` puts binaries in `$GOBIN`, or `$(go env GOPATH)/bin` (by default `~/go/bin`) — not in `/usr/local/go/bin`. Add it too:

```bash
export PATH=$PATH:$(go env GOPATH)/bin
```

## Fix 4: works in your shell but not with sudo

`sudo` uses its own `secure_path`, so `sudo go build` can fail even when `go build` works. Usually you don't need root to build; if you do, use the full path:

```bash
sudo /usr/local/go/bin/go build ./...
```

## Fix 5: IDEs, CI and Docker

- **VS Code / GoLand** started before you edited `PATH` won't see the change; restart them.
- **CI:** use the official setup step for your CI system (for GitHub Actions, `actions/setup-go`) instead of relying on a preinstalled Go.
- **Docker:** build from an official image such as `golang:1.X` rather than installing Go in a generic base image; `go` is already on `PATH` there.

## Fix 6: Go is installed but `go version` shows the old one

Several installs on `PATH` (apt + tarball, or Homebrew + tarball) — the first match wins. Find them:

```bash
which -a go
```

Remove the one you don't want, or put `/usr/local/go/bin` earlier in `PATH`.
