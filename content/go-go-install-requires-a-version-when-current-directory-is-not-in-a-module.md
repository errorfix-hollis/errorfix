---
error: "go: 'go install' requires a version when current directory is not in a module"
error_full: |
  $ go install github.com/golangci/golangci-lint/cmd/golangci-lint
  go: 'go install' requires a version when current directory is not in a module
  	Try 'go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest' to install the latest version
cat: go
description: "Outside a Go module, go install needs an explicit version suffix for remote packages. Add @latest or a tag, or run it inside your module; plus how to get the installed binary on PATH."
tldr: "Add a version: `go install github.com/user/tool/cmd/tool@latest` (or `@v1.2.3`). The binary goes to `$(go env GOPATH)/bin` (or `GOBIN`), so add that to PATH: `export PATH=\"$PATH:$(go env GOPATH)/bin\"`. To build a package from your own module, run `go install ./cmd/tool` inside the module directory."
keywords: go install requires a version when current directory is not in a module @latest go get deprecated install binary gopath bin gobin path
related: [go-cannot-find-main-module, go-command-not-found, go-no-required-module-provides-package]
---
## What it means

Since Go 1.16, `go install` works in two modes:

- **`go install pkg@version`**: download that version and build it, ignoring any `go.mod` in the current directory. This is how you install tools.
- **`go install pkg`** (no version): build the package using the module in the current directory, with the versions from its `go.mod`.

You ran the second form in a directory that has no `go.mod`, so Go has no module to resolve the package from and asks for a version.

## Cause 1: installing a tool from an old README

Many READMEs still say `go get -u github.com/...` or `go install github.com/...` without a version.

### Fix 1

Add `@latest` or a specific version:

```bash
go install golang.org/x/tools/gopls@latest
go install honnef.co/go/tools/cmd/staticcheck@latest
go install golang.org/x/tools/cmd/stringer@latest
```

Pin a version in scripts and CI so builds are repeatable.

The path must point to a `main` package, often under `cmd/`. If you get `not a main package`, look in the repository for the `cmd/<name>` folder.

## Cause 2: using `go get` to install binaries

In current Go versions, `go get` only manages dependencies in `go.mod`; it no longer builds and installs commands. Outside a module it fails.

### Fix 2

Replace `go get -u example.com/tool` with `go install example.com/tool@latest`.

## Cause 3: you meant to build your own project

You are in the wrong directory, or the project doesn't have a `go.mod` yet.

### Fix 3

```bash
cd ~/src/myproject       # the folder with go.mod
go install ./cmd/myapp   # or: go install .
```

If there is no `go.mod`, create one first:

```bash
go mod init example.com/myproject
go mod tidy
```

## Cause 4: the module uses replace directives

`go install pkg@version` refuses modules whose `go.mod` contains `replace` or `exclude` directives, because the result would differ from a normal build. The error says so explicitly.

### Fix 4

Clone the repository and install from inside it:

```bash
git clone https://github.com/user/tool
cd tool
go install ./cmd/tool
```

## After installing: command not found

Installed binaries go to `GOBIN` if set, otherwise `$(go env GOPATH)/bin` (usually `~/go/bin`). Add it to PATH:

```bash
echo 'export PATH="$PATH:$(go env GOPATH)/bin"' >> ~/.bashrc
source ~/.bashrc
```

On Windows the folder is `%USERPROFILE%\go\bin`; add it in **Environment Variables** and open a new terminal.
