---
error: "package command-line-arguments is not a main package"
error_full: |
  $ go run utils.go
  package command-line-arguments is not a main package
  $ go run .
  package example.com/myapp/internal/db is not a main package
  go run: cannot run non-main package
cat: go
description: "`go run` needs a package named `main` with a `func main()`. You pointed them at a library package (or a file with another package clause). Point at the main package or rename it."
tldr: "Make the program's entry file start with `package main` and define `func main()`. Run the main package, not a library: `go run ./cmd/myapp` or `go run .` from the folder that has `package main`. Library packages are tested with `go test ./...`, not run."
keywords: go run package command-line-arguments is not a main package cannot run non-main package func main cmd directory go build library package main go install
related: [go-cannot-find-main-module, go-undefined, go-build-constraints-exclude-all-go-files]
---
## What it means

Only a package declared as `package main` produces an executable, and it must contain `func main()`. When you `go run` something else, Go refuses:

- `package command-line-arguments is not a main package`: you listed `.go` files directly (`go run x.go`) and they declare some other package. `command-line-arguments` is the name Go gives to a package made from a list of files.
- `package example.com/myapp/foo is not a main package`: you ran a directory or import path whose package is not `main`.
- `go run: cannot run non-main package`: the wording used by older Go versions for the same problem.

Check the package clause:

```bash
head -1 *.go
go list -f '{{.Name}}' .
```

## Fix 1: the entry file must be package main

```go
package main

import "fmt"

func main() {
    fmt.Println("hello")
}
```

A folder can only contain one package (plus `_test` packages). If you have `package main` in one file and `package utils` in another in the same folder, you get `found packages main (main.go) and utils (utils.go)` instead; move the library code to its own folder.

## Fix 2: run the right folder

In the common layout:

```text
myapp/
  go.mod
  cmd/myapp/main.go      // package main
  internal/db/db.go      // package db
```

run the command package:

```bash
go run ./cmd/myapp
go build -o bin/myapp ./cmd/myapp
```

Running `go run .` from the repo root, or from `internal/db`, fails because those aren't `main` packages (and the root may have no Go files at all).

## Fix 3: list all files of the main package

`go run main.go` compiles only `main.go`. If `main` uses functions from `helpers.go` (also `package main`) you get `undefined:` errors instead. Run the whole package rather than single files:

```bash
go run .
```

## Fix 4: you meant to test a library

A library package has no entry point. Exercise it with tests:

```bash
go test ./internal/db
go test ./...
```

or write a small `main` in `cmd/` or an `example_test.go`.

## Fix 5: installing a tool

`go install` needs the path of the `main` package, not the module root (unless the root is itself `package main`):

```bash
go install example.com/myapp/cmd/myapp@latest
```
