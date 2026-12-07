---
error: "error: failed to select a version for the requirement"
error_full: |
  error: failed to select a version for the requirement `serde = "^1.0.300"`
  candidate versions found which didn't match: 1.0.210, 1.0.209, 1.0.208, ...
  location searched: crates.io index
  required by package `myapp v0.1.0 (/home/me/myapp)`
cat: rust
description: "Cargo couldn't find a version of a crate that satisfies every requirement: the version doesn't exist (yet), your registry index is stale, it was yanked, or two crates need incompatible versions or the same native library."
tldr: "Check the versions that exist with `cargo search <crate>` or `cargo info <crate>` and fix the version in Cargo.toml. Refresh the index with `cargo update`. For conflicts between dependencies, inspect with `cargo tree -i <crate>` and upgrade the crate that pins the old version; for `links` conflicts (e.g. two versions of libsqlite3-sys), make all crates use the same major version."
keywords: rust cargo failed to select a version for the requirement candidate versions found which didn't match yanked offline index links conflict failed to select a version for which could resolve this conflict cargo update cargo tree -i rust-version msrv
related: [rust-e0463-cant-find-crate, rust-failed-to-run-custom-build-command-for-openssl-sys, rust-e0432-unresolved-import]
---
## What it means

Cargo resolves every dependency in your tree to one concrete version that satisfies all `Cargo.toml` requirements and the lockfile. When no candidate works, it prints this error. The lines below it tell you which situation you're in.

## Cause 1: the version doesn't exist (typo or too new)

`candidate versions found which didn't match` lists what does exist. Check:

```bash
cargo search serde --limit 1
cargo info serde          # cargo 1.82+
```

and correct Cargo.toml:

```toml
[dependencies]
serde = "1.0"
```

Common mistakes are copying a version from a newer README or GitHub `main` that isn't published yet, or a typo like `"1.0.2100"`.

## Cause 2: a stale local index or offline mode

If the version was released recently, your cached index may not know it. Update:

```bash
cargo update
```

If you're building with `--offline`, `--frozen` or `net.offline = true` in `.cargo/config.toml`, Cargo only uses what it has cached. Build once online, or vendor dependencies (`cargo vendor`).

Behind a mirror or a company registry (`[source]` replacement), the mirror may lag behind crates.io.

## Cause 3: the version was yanked

Yanked versions can't be newly selected. `cargo info` and the crate's page on crates.io show yanked releases. Choose another version. An existing `Cargo.lock` that already references a yanked version keeps working.

## Cause 4: two dependencies need incompatible versions

```
error: failed to select a version for `tokio`.
    ... required by package `old-crate v0.3.0`
versions that meet the requirements `^0.2` are: 0.2.25, ...
```

Find who requires what:

```bash
cargo tree -i tokio            # who depends on tokio
cargo tree -d                  # crates present in several versions
```

Fix by upgrading the crate that pins the old version (`cargo update -p old-crate`, or bump it in Cargo.toml), or pin a version that satisfies everyone:

```bash
cargo update -p tokio --precise 1.38.0
```

Cargo can normally keep two *semver-incompatible* versions (e.g. 0.2 and 1.x) side by side, so this conflict usually means both requirements are within the same compatibility range, or `links` is involved.

## Cause 5: native library `links` conflict

```
package `libsqlite3-sys` links to the native library `sqlite3`, but it conflicts with a previous package which links to `sqlite3` as well
```

Only one crate in the whole graph may link a given native library, so you can't have two versions of `libsqlite3-sys` (or `openssl-sys`, `rusqlite` + `sqlx` combinations) at once. Pick versions of the higher-level crates (`rusqlite`, `sqlx`, `diesel`) that depend on the same `libsqlite3-sys` major version; their changelogs list which they use.

## Cause 6: rust-version (MSRV)

If a candidate requires a newer Rust than you have, update the toolchain (`rustup update`) or pin an older crate version. Since Rust 1.84, the resolver can prefer versions compatible with your `rust-version` (`resolver = "3"`, default in edition 2024).
