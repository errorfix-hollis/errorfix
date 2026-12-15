---
error: "go: GOPATH entry is relative; must be absolute path"
error_full: |
  go: GOPATH entry is relative; must be absolute path: "~/go".
  For more details see: 'go help gopath'
cat: go
description: "The GOPATH environment variable (or the value saved with `go env -w`) contains a relative path. Go requires every GOPATH entry to be absolute. Usually a `~` that the shell never expanded, or a path like `go` or `./go`."
tldr: "Set an absolute path, using `$HOME` instead of a quoted `~`: `export GOPATH=\"$HOME/go\"` in ~/.bashrc / ~/.zshrc. If it was saved with `go env -w`, reset it: `go env -u GOPATH`. Check with `go env GOPATH`. Usually you can just unset GOPATH; Go defaults to `$HOME/go`."
keywords: go gopath entry is relative must be absolute path tilde home go env -w go env -u gopath bashrc zshrc vscode go help gopath
related: [go-cannot-find-goroot-directory, go-cannot-find-main-module, go-command-not-found]
---
## What it means

GOPATH is where Go keeps downloaded modules (`$GOPATH/pkg/mod`) and installed binaries (`$GOPATH/bin`). Go refuses any entry that isn't an absolute path, because a relative one would point somewhere different depending on the current directory.

See the value Go actually uses and where it comes from:

```bash
go env GOPATH
echo "$GOPATH"
cat "$(go env GOENV)" 2>/dev/null     # values saved with go env -w
```

## Cause 1: a quoted `~`

The shell only expands `~` when it is unquoted at the start of a word. These leave a literal `~`:

```bash
export GOPATH="~/go"       # wrong: Go sees the characters ~/go
export GOPATH='~/go'       # wrong
```

Use `$HOME`, which expands inside double quotes:

```bash
export GOPATH="$HOME/go"
export PATH="$PATH:$GOPATH/bin"
```

Put that in `~/.bashrc`, `~/.zshrc` or `~/.profile`, then open a new terminal (or `source` the file).

The same applies to `.env` files, Dockerfiles (`ENV GOPATH=~/go` is not expanded) and CI YAML. In a Dockerfile, write the full path:

```dockerfile
ENV GOPATH=/go
```

## Cause 2: a value saved with `go env -w`

`go env -w` writes to Go's own config file (shown by `go env GOENV`) and that value applies even when the shell variable is unset. If a relative value got in there, remove it:

```bash
go env -u GOPATH
go env GOPATH
```

An environment variable set in the shell overrides the file, so check both.

## Cause 3: just unset it

Since modules became the default, most people don't need to set GOPATH at all. If it is unset, Go uses `$HOME/go` on Linux and macOS and `%USERPROFILE%\go` on Windows:

```bash
unset GOPATH
go env GOPATH     # /home/you/go
```

Remove the line from your shell startup file if you don't need a custom location.

## Cause 4: multiple entries with one bad element

GOPATH can be a list separated by `:` (Linux/macOS) or `;` (Windows). Every element must be absolute:

```bash
export GOPATH="$HOME/go:$HOME/work/go"
```

A list such as `GOPATH=go:$HOME/go` fails because of the first element.

## Editors and Windows

- **VS Code**: check the `go.gopath` setting and the `go.toolsEnvVars` setting; a relative path there produces the same error when the extension runs Go tools. Removing the setting is usually best.
- **Windows**: set it under *System Properties > Environment Variables* to a full path such as `C:\Users\you\go`. In PowerShell: `$env:GOPATH = "$env:USERPROFILE\go"`.

Then confirm with `go env GOPATH` and run your command again.
