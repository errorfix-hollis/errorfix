---
error: "go: cannot find GOROOT directory"
error_full: |
  go: cannot find GOROOT directory: /usr/local/go
  go: cannot find GOROOT directory: c:\go
cat: go
description: "The GOROOT environment variable (or a GOROOT entry in your Go env file) points to a folder that no longer contains a Go installation, often after upgrading, moving or reinstalling Go."
tldr: "Usually you don't need GOROOT at all: remove it with `unset GOROOT` and delete the `export GOROOT=...` line from ~/.bashrc / ~/.zshrc (on Windows, delete the GOROOT user/system variable). Then check `which go` and `go env GOROOT`."
keywords: go cannot find goroot directory goroot environment variable /usr/local/go homebrew upgrade windows c:\go go env goenv unset reinstall vscode
related: [go-command-not-found, go-package-is-not-in-std, go-module-requires-go-running-go]
---
## What it means

`GOROOT` is where the Go toolchain itself (compiler, standard library) is installed. The `go` command can work this out on its own from the location of the `go` binary, so normally you never set it. If `GOROOT` **is** set and the directory doesn't exist, `go` refuses to run with this error.

Typical triggers:

- You installed Go to a new location, or installed it with a package manager, but an old `export GOROOT=/usr/local/go` is still in your shell profile.
- Homebrew upgraded Go and `GOROOT` pointed at a versioned Cellar path that was removed.
- On Windows, the installer was removed or changed, and a `GOROOT` variable still points to `C:\Go`.

## Step 1: see where it comes from

```bash
echo "$GOROOT"
which -a go
grep -n GOROOT ~/.bashrc ~/.bash_profile ~/.profile ~/.zshrc 2>/dev/null
```

Go also reads settings from its env file. Print its path:

```bash
go env GOENV
```

(If `go` fails entirely, look at `~/.config/go/env` on Linux, `~/Library/Application Support/go/env` on macOS, or `%AppData%\go\env` on Windows.) If that file has a `GOROOT=` line, remove it.

## Fix 1: unset GOROOT (recommended)

```bash
unset GOROOT
go version
go env GOROOT
```

If that works, delete the `export GOROOT=...` line from your shell profile so it doesn't come back, then open a new terminal.

You still need the Go `bin` directory on your `PATH` (e.g. `export PATH=$PATH:/usr/local/go/bin`), and optionally `$(go env GOPATH)/bin` for installed tools. That's separate from GOROOT.

## Fix 2: point GOROOT at the real install

Only if you deliberately keep several Go versions in custom locations: set GOROOT to the folder that contains `bin/go` and `src/`:

```bash
ls /usr/local/go/bin/go         # check the path is real
export GOROOT=/usr/local/go
export PATH=$GOROOT/bin:$PATH
```

Make sure the `go` binary found first on `PATH` belongs to that same GOROOT, otherwise you get mismatched toolchain errors.

## Fix 3: Windows

1. Open **Edit the system environment variables** → **Environment Variables**.
2. Delete `GOROOT` under both *User variables* and *System variables* (or correct it to the actual folder, by default `C:\Program Files\Go`).
3. Make sure `Path` contains the `bin` folder of your Go install.
4. Close and reopen terminals and your editor, which keep the old environment until restarted.

## Fix 4: reinstall Go

If the install directory really is gone, reinstall from go.dev/dl or your package manager, e.g.:

```bash
brew install go           # macOS
sudo apt install golang   # Debian/Ubuntu (may be an older version)
```

## Editors

VS Code's Go extension and GoLand can have their own GOROOT setting. If the terminal works but the editor still shows the error, check the editor's Go settings (in VS Code, `go.goroot` in settings.json) and restart it.
