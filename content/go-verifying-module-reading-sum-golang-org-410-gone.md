---
error: "verifying module: reading https://sum.golang.org/lookup/...: 410 Gone"
error_full: |
  go: github.com/acme/internal-lib@v1.4.0: verifying module: github.com/acme/internal-lib@v1.4.0: reading https://sum.golang.org/lookup/github.com/acme/internal-lib@v1.4.0: 410 Gone
  	server response: not found: github.com/acme/internal-lib@v1.4.0: invalid version: unknown revision v1.4.0
cat: go
description: "The Go command asked the public checksum database (sum.golang.org) to verify a module version, and it answered that it can't find it. Either the module is private (the public servers can't see it), or that version/tag doesn't exist."
tldr: "For private modules, tell Go to skip the public proxy and checksum DB: `go env -w GOPRIVATE=github.com/acme/*` and make sure git can authenticate (e.g. `git config --global url.\"git@github.com:\".insteadOf \"https://github.com/\"`). For public modules, check the version exists: `go list -m -versions github.com/owner/repo`."
keywords: go verifying module 410 gone sum.golang.org lookup server response not found unknown revision invalid version goprivate gonosumdb goproxy private repository go mod tidy go get
related: [go-missing-go-sum-entry, go-no-required-module-provides-package, go-module-found-but-does-not-contain-package]
---
## What it means

By default, Go downloads modules through `proxy.golang.org` and verifies their hashes against the checksum database `sum.golang.org`. Both are public services: they can only fetch code from public repositories. When the lookup fails they reply `404 Not Found` or `410 Gone`, and the `server response:` line underneath says why — the important part is usually `unknown revision` or `repository not found`.

Two very different situations produce this.

## Cause 1: the module is private

The public servers can't clone your company's or your own private repo, so verification fails. Mark the module path as private; Go then fetches it directly with git and skips the proxy and checksum database for it:

```bash
go env -w GOPRIVATE='github.com/acme/*'
# several patterns, comma-separated:
go env -w GOPRIVATE='github.com/acme/*,gitlab.example.com/*'
```

`GOPRIVATE` sets the defaults for `GONOPROXY` and `GONOSUMDB`, so you normally don't need those separately. Check what's in effect with `go env GOPRIVATE GONOSUMDB GONOPROXY`.

Then make sure git itself can access the repo, because Go now clones it directly. With SSH keys:

```bash
git config --global url."git@github.com:".insteadOf "https://github.com/"
```

or with an HTTPS token in `~/.netrc`:

```
machine github.com login your-user password <personal-access-token>
```

Test outside Go: `git ls-remote https://github.com/acme/internal-lib` should list refs without prompting.

In CI and Docker builds, set `GOPRIVATE` as an environment variable (`ENV GOPRIVATE=github.com/acme/*` or in the pipeline config), since `go env -w` on your laptop doesn't carry over.

## Cause 2: the version doesn't exist (public module)

If the module is public, `unknown revision vX.Y.Z` means there's no such tag. Typical reasons:

- A typo in `go.mod` or the `go get` command.
- The tag was never pushed (`git push origin v1.4.0`), or was deleted.
- The tag isn't valid semver for Go (`1.4.0` without the `v`, or a `v2+` major version without the `/v2` module path suffix).

List what actually exists:

```bash
go list -m -versions github.com/owner/repo
```

and pick a real version:

```bash
go get github.com/owner/repo@latest
go mod tidy
```

## Cause 3: a fork or replace pointing at a private copy

If you use a fork via `replace` and the fork is private, add its path to `GOPRIVATE` too. A `replace` to a local directory (`=> ../repo`) needs no network at all.

## Don't just disable verification

Setting `GOSUMDB=off` or `GONOSUMDB=*` globally makes the error go away, but it removes protection against tampered dependencies. Scope the exception to your private paths with `GOPRIVATE` instead.
