---
error: "go: inconsistent vendoring"
error_full: |
  go: inconsistent vendoring in /home/me/app:
  	github.com/google/uuid@v1.6.0: is explicitly required in go.mod, but not marked as explicit in vendor/modules.txt
  	github.com/pkg/errors@v0.9.1: is marked as explicit in vendor/modules.txt, but not explicitly required in go.mod

  	To ignore the vendor directory, use -mod=readonly or -mod=mod.
  	To sync the vendor directory, run:
  		go mod vendor
cat: go
description: "The project has a vendor/ directory, and its vendor/modules.txt no longer matches go.mod. Go uses vendor/ automatically, so any change to go.mod without re-vendoring triggers this."
tldr: "Run `go mod tidy && go mod vendor` and commit the updated `vendor/`. If you don't want vendoring, delete the `vendor/` directory (or build with `-mod=mod`). In a Go workspace (`go.work`), use `go work vendor` instead."
keywords: go inconsistent vendoring vendor modules.txt is explicitly required in go.mod but not marked as explicit go mod vendor -mod=mod -mod=readonly go work vendor golang
related: [go-missing-go-sum-entry, go-updates-to-go-mod-needed, go-no-required-module-provides-package]
---
## What it means

When a module has a `vendor/` directory at its root and its `go.mod` declares Go 1.14 or later, the `go` command builds from `vendor/` by default (as if `-mod=vendor` were set). `vendor/modules.txt` records which module versions were vendored and which are direct requirements. Before building, Go checks that this file matches `go.mod`. If not, it stops with `inconsistent vendoring` and lists every mismatch.

Typical triggers:

- `go get` / editing `go.mod` without running `go mod vendor` afterwards
- a merge or rebase that updated `go.mod` but not `vendor/`
- switching to a Go version that records `modules.txt` differently
- `vendor/` listed in `.gitignore` partially, so only some files were committed

## Fix 1: re-vendor (keep using vendor/)

```bash
go mod tidy
go mod vendor
git add go.mod go.sum vendor
git commit -m "Re-vendor dependencies"
```

`go mod vendor` rewrites `vendor/` and `vendor/modules.txt` from `go.mod`. Make sure the Go version you run is the one the project uses (`go version`, and the `go`/`toolchain` lines in `go.mod`); a different version can produce a slightly different `modules.txt`.

## Fix 2: stop using vendor/

If the project doesn't need vendoring, remove the directory and use the module cache:

```bash
rm -rf vendor
go build ./...
```

Or keep the directory but ignore it for one command:

```bash
go build -mod=mod ./...
GOFLAGS=-mod=mod go test ./...
```

`-mod=mod` may update `go.mod`; `-mod=readonly` uses the module cache but fails if `go.mod` needs changes.

## Fix 3: Go workspaces

With a `go.work` file, `go mod vendor` in a single module isn't enough. Since Go 1.22, vendor the whole workspace from its root:

```bash
go work sync
go work vendor
```

This creates `vendor/` next to `go.work`. On older Go versions, workspaces don't support vendoring; delete stray `vendor/` directories or build with `GOWORK=off` inside one module.

## Fix 4: CI and Docker builds

If it works locally but fails in CI, the CI checkout probably has a stale or partial `vendor/`:

- check `git status vendor/` locally and commit everything
- make sure `.dockerignore` doesn't exclude `vendor/` while `go.mod` still expects it, or vice versa
- add a check step so it can't drift again:

```bash
go mod vendor
git diff --exit-code -- vendor go.mod go.sum
```
