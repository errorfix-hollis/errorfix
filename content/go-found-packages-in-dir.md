---
error: "found packages main (main.go) and utils (utils.go) in dir"
error_full: |
  found packages main (main.go) and utils (utils.go) in /home/me/myapp
  main.go:5:2: found packages handlers (user.go) and main (main.go) in /home/me/myapp
cat: go
description: "Go allows only one package per directory, and this folder has .go files declaring different package names. Move the files into their own directory or make the package clauses match."
tldr: "All non-test `.go` files in one directory must have the same `package` line. Move the other package into a subfolder (e.g. `utils/utils.go` with `package utils`) and import it as `<module>/utils`, or change the clause to match. Test files may use `package <name>_test`. Exclude stray scripts with `//go:build ignore`."
keywords: go found packages main and in directory one package per directory package clause mismatch subdirectory import module path _test package go build ignore gopls vscode
related: [go-cannot-run-non-main-package, go-undefined, go-cannot-find-main-module]
---
## What it means

In Go, a **directory is a package**. Every `.go` file in a folder must start with the same `package name` line. The only exception is external test files ending in `_test.go`, which may use `package name_test`.

The error lists two package names and one file for each, so you can see which files disagree:

```
found packages main (main.go) and utils (utils.go) in /home/me/myapp
```

## Cause 1: helper code in the same folder as main

A common beginner layout:

```
myapp/
  go.mod          module example.com/myapp
  main.go         package main
  utils.go        package utils    <- different package, same folder
```

**Option A: keep it in the same package.** If `utils.go` is just helpers for this program, change its first line to `package main`. Functions are then usable directly, without import.

**Option B: make a real package in a subdirectory:**

```
myapp/
  go.mod
  main.go             package main
  utils/
    utils.go          package utils
```

```go
// utils/utils.go
package utils

func Greet(name string) string { return "Hello, " + name } // exported: capital G
```

```go
// main.go
package main

import (
    "fmt"
    "example.com/myapp/utils" // module path from go.mod + folder
)

func main() { fmt.Println(utils.Greet("Go")) }
```

The import path is the module path from `go.mod` plus the folder, not a relative path like `./utils`. Only names starting with a capital letter are visible to other packages.

## Cause 2: several programs in one folder

Two files that each declare `package main` with their own `func main()` give `main redeclared` instead; a file with a different package name gives this error. Put each program in its own directory, the usual convention being `cmd/`:

```
cmd/server/main.go
cmd/migrate/main.go
```

Build or run one with `go run ./cmd/server`.

## Cause 3: test files with the wrong package name

`user_test.go` may use `package handlers` (same package, can access unexported names) or `package handlers_test` (black-box test). Any other name, for example `package main` in a test inside `handlers/`, causes the error. Fix the clause.

## Cause 4: a stray or generated file

A scratch file, a copied example, or a code-generation script (`gen.go` with `package main`) sitting in a library folder triggers it. Delete or move it, or exclude it from normal builds with a build constraint at the very top of the file:

```go
//go:build ignore

package main
```

Then run it explicitly with `go run gen.go`.

## Cause 5: the editor shows it but `go build` works

gopls (VS Code Go extension) reports this when it sees a file the build would skip, or after you renamed packages. Save all files and run *Go: Restart Language Server*. If `go build ./...` and `go vet ./...` pass, the build itself is fine.

Check what Go sees in a folder:

```bash
go list -f '{{.Name}} {{.GoFiles}} {{.IgnoredGoFiles}}' ./...
```
