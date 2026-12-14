---
error: "error[E0554]: `#![feature]` may not be used on the stable release channel"
error_full: |
  error[E0554]: `#![feature]` may not be used on the stable release channel
   --> src/lib.rs:1:12
    |
  1 | #![feature(test)]
    |            ^^^^
cat: rust
description: "Code (yours or a dependency's) enables an unstable feature with #![feature(...)], which only nightly Rust compilers accept. Use a nightly toolchain or remove the unstable feature."
tldr: "Build with nightly: `rustup toolchain install nightly` then `cargo +nightly build`, or pin it per project with `rustup override set nightly` or a `rust-toolchain.toml`. If a dependency causes it, disable its `nightly` Cargo feature or upgrade it to a version that builds on stable."
keywords: rust e0554 feature may not be used on the stable release channel nightly rustup toolchain override rust-toolchain.toml cargo +nightly unstable feature
related: [rust-e0658-use-of-unstable-library-feature, rust-package-cannot-be-built-because-it-requires-rustc-or-newer, rust-failed-to-select-a-version-for-the-requirement]
---
## What it means

`#![feature(name)]` at the top of a crate turns on an unstable language or library feature. Unstable features can change or disappear, so only the **nightly** compiler accepts the attribute. Stable and beta compilers stop with E0554 on every such line.

Check which compiler you're using:

```bash
rustc --version          # e.g. rustc 1.83.0 (stable)
rustup show              # active toolchain and why it was chosen
```

The file path in the error tells you whether the attribute is in your code (`src/...`) or in a dependency (`~/.cargo/registry/...`).

## Fix 1: use nightly for this project

Install nightly and use it for one command:

```bash
rustup toolchain install nightly
cargo +nightly build
cargo +nightly test
```

Or make nightly the default inside this directory only:

```bash
rustup override set nightly
```

To commit the choice so CI and teammates use it too, add `rust-toolchain.toml` at the project root:

```toml
[toolchain]
channel = "nightly"
```

You can pin a specific date for reproducible builds, e.g. `channel = "nightly-2024-11-01"`. Nightly builds occasionally break crates that rely on unstable features, so pinning avoids surprises.

## Fix 2: remove the feature (stay on stable)

Often the feature has since been stabilized, or there is a stable alternative. Remove the `#![feature(...)]` line and build on stable: if the code compiles, the feature has already been stabilized. (On nightly, rustc warns `the feature ... has been stable since ...` for such attributes.)

Common cases:

- `#![feature(test)]` for `#[bench]` benchmarks: use the `criterion` crate on stable instead.
- `async_fn_in_trait`, `let_chains`, `generic_associated_types` and many others became stable in later releases. Updating stable Rust (`rustup update stable`) and removing the attribute is enough.

## Fix 3: a dependency needs nightly

Look at the path in the error. If it's inside `~/.cargo/registry`, a crate you depend on uses unstable features. Usually that's because a `nightly` (or similarly named) Cargo feature was enabled:

```toml
# Cargo.toml - remove the nightly feature
somecrate = { version = "1", features = ["nightly"] }
```

Run `cargo tree -e features -i somecrate` to see who enables it. Otherwise, update the crate (`cargo update -p somecrate`), since many crates moved to stable over time, or build with nightly.

## Fix 4: your editor or CI uses a different toolchain

If `cargo build` works in your terminal but the IDE or CI fails, they probably use stable. A `rust-toolchain.toml` in the repo makes rustup-based tools (rust-analyzer, CI using rustup) pick the same toolchain. In GitHub Actions, make sure the setup step installs nightly.

## About RUSTC_BOOTSTRAP

Setting the `RUSTC_BOOTSTRAP=1` environment variable makes a stable compiler accept `#![feature]`. It exists for building the compiler itself, and using it gives you nightly's instability without a nightly compiler. Prefer a real nightly toolchain.
