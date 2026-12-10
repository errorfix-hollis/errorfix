---
error: "error: package cannot be built because it requires rustc or newer"
error_full: |
  error: package `clap_lex v0.7.4` cannot be built because it requires rustc 1.74 or newer, while the currently active rustc version is 1.70.0
  Either upgrade to rustc 1.74 or newer, or use
  cargo update clap_lex@0.7.4 --precise ver
  where `ver` is the latest version of `clap_lex` supporting rustc 1.70.0
cat: rust
description: "A dependency declares a minimum supported Rust version (`rust-version` in its Cargo.toml) that is newer than your compiler. Cargo refuses to build it. Upgrade Rust, or pin that dependency to an older version that supports your compiler."
tldr: "Upgrade the toolchain: `rustup update stable` (check with `rustc --version`). If you must stay on the old compiler, downgrade the crate: `cargo update clap_lex --precise <older-version>` (pick a version whose `rust-version` fits). On Cargo 1.84+ you can let the resolver pick compatible versions with `incompatible-rust-versions = \"fallback\"` under `[resolver]` in `.cargo/config.toml`."
keywords: rust cargo error package cannot be built because it requires rustc or newer currently active rustc version msrv rust-version rustup update cargo update precise rust-toolchain.toml apt rustc old resolver incompatible-rust-versions fallback
related: [rust-failed-to-select-a-version-for-the-requirement, rust-could-not-find-cargo-toml, rust-linker-cc-not-found]
---
## What it means

Crates can declare a minimum supported Rust version (MSRV):

```toml
[package]
name = "clap_lex"
rust-version = "1.74"
```

Cargo compares that to the `rustc` it's about to use and stops if yours is older. Usually a `cargo update` (or a fresh `Cargo.lock`) pulled in a newer release of some dependency that raised its MSRV.

Check what you're actually running:

```bash
rustc --version
cargo --version
which rustc            # ~/.cargo/bin/rustc = rustup; /usr/bin/rustc = distro package
rustup show            # active toolchain and why (override, rust-toolchain.toml, default)
```

## Fix 1: upgrade Rust (best option)

With rustup:

```bash
rustup update stable
rustc --version
```

If `which rustc` shows `/usr/bin/rustc`, you're using your distribution's package, which is often several releases behind. Install rustup and make sure `~/.cargo/bin` comes first in `PATH`:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

## Fix 2: a pinned toolchain is holding you back

`rustup show` may report that the version comes from a `rust-toolchain.toml` (or `rust-toolchain`) file in the project, or from a directory override:

```toml
# rust-toolchain.toml
[toolchain]
channel = "1.70.0"
```

Bump the channel if the project can move forward, or remove the override with `rustup override unset`.

In Docker, use a newer base image tag (`rust:1-slim` tracks the latest stable 1.x) instead of an old fixed tag.

## Fix 3: stay on the old compiler, pin the dependency

The error tells you the exact command. Pick a version of the crate whose `rust-version` your compiler meets (see the crate's changelog or its page on crates.io / docs.rs):

```bash
cargo update clap_lex --precise <older-version>
```

If the crate isn't a direct dependency, find out who pulls it in:

```bash
cargo tree -i clap_lex
```

You may need to downgrade the parent crate instead (e.g. `cargo update clap --precise <older>`). Commit `Cargo.lock` so the pinned versions stick in CI.

## Fix 4: MSRV-aware resolver (Cargo 1.84+)

Newer Cargo can prefer dependency versions compatible with your `rust-version`. Declare your own MSRV and enable the fallback behaviour:

```toml
# Cargo.toml
[package]
rust-version = "1.70"
```

```toml
# .cargo/config.toml
[resolver]
incompatible-rust-versions = "fallback"
```

Then regenerate the lock file with `cargo update`. This needs a new Cargo for resolving; the resulting `Cargo.lock` can then be built by the older toolchain. Projects using `resolver = "3"` (the default with edition 2024) get this behaviour automatically.

## Library authors

If you publish a crate, set `rust-version` in `Cargo.toml` and test it in CI with that exact toolchain (`rustup toolchain install 1.70.0` and `cargo +1.70.0 check`), so users get this clear error instead of a confusing compile failure.
