---
error: "package X is not in std"
error_full: |
  main.go:5:2: package slices is not in GOROOT (/usr/lib/go-1.19/src/slices)
  main.go:6:2: package myapp/internal/config is not in std (/usr/local/go/src/myapp/internal/config)
cat: go
description: "Go treated an import path as a standard library package and didn't find it in GOROOT. Either the package is newer than your Go toolchain (slices, maps, log/slog...), or a local import path doesn't start with your module path."
tldr: "Check `go version`: `slices`, `maps`, `cmp` and `log/slog` need Go 1.21+, so upgrade Go. For your own packages, import them with the full module path from go.mod (e.g. `example.com/myapp/internal/config`), and make sure you're inside a module (`go mod init example.com/myapp`)."
keywords: go golang package is not in std is not in goroot slices maps cmp log/slog go version upgrade module path import local package go.mod go mod init go111module
related: [go-no-required-module-provides-package, go-cannot-find-main-module, go-module-requires-go-running-go]
---
## What it means

An import path whose first element has no dot (`fmt`, `slices`, `myapp/config`) is looked up in the standard library. If no such directory exists under `$GOROOT/src`, Go reports `is not in std` (older versions say `is not in GOROOT`). The path in parentheses shows exactly where it looked.

Two very different situations produce it.

## Cause 1: the std package is newer than your Go

Standard library packages are added in specific releases. With an older toolchain they simply don't exist:

| Package | Added in |
|---|---|
| `slices`, `maps`, `cmp`, `log/slog` | Go 1.21 |
| `math/rand/v2` | Go 1.22 |
| `iter`, `unique` | Go 1.23 |

Check the version that's actually running:

```bash
go version
which -a go
go env GOROOT
```

Distro packages are often old (the `/usr/lib/go-1.19` path above is an Ubuntu package). Install a current release from go.dev/dl, or let the toolchain switch automatically by requiring a newer version in `go.mod`, which works with Go 1.21+:

```bash
go get go@1.23
```

For code that must still build on old Go, use `golang.org/x/exp/slices` / `golang.org/x/exp/maps` instead.

Also check your editor: VS Code and GoLand may use a different Go binary than your terminal.

## Cause 2: local import without the module path

In module mode, your own packages are imported with the module path from `go.mod` as prefix:

```
// go.mod
module example.com/myapp
```

```go
import "myapp/internal/config"                 // wrong: looked up in std
import "example.com/myapp/internal/config"     // right
```

If your `go.mod` really says `module myapp`, then `myapp/internal/config` is correct and the problem is that Go isn't using that `go.mod` (see Cause 3). Module paths without a dot work locally, but a dotted path (e.g. `github.com/you/myapp`) avoids confusion with std.

## Cause 3: not inside a module (or GO111MODULE=off)

If there's no `go.mod` in the current directory or any parent, or modules are turned off, Go falls back to GOPATH/std lookups:

```bash
go env GOMOD          # empty or /dev/null = no module found
go env GO111MODULE    # should be empty or "on"
```

Fix:

```bash
go mod init example.com/myapp
go mod tidy
go env -u GO111MODULE     # if it was set to off
```

Run `go build ./...` from the directory containing `go.mod` (or use a `go.work` file for multi-module setups).

## Cause 4: typo in a std import

`import "string"` (instead of `strings`) or `"encoding/Json"` gives the same message. Import paths are case-sensitive. Let `goimports` or your editor manage imports to avoid this.
