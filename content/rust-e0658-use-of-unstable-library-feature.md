---
error: "error[E0658]: use of unstable library feature"
error_full: |
  error[E0658]: use of unstable library feature 'is_some_and'
   --> src/main.rs:4:15
    |
  4 |     if config.is_some_and(|c| c.enabled) {
    |               ^^^^^^^^^^^
    |
    = note: see issue #93050 <https://github.com/rust-lang/rust/issues/93050> for more information
cat: rust
description: "Your code (or a dependency) uses a language or standard-library feature that your compiler only offers as unstable. Usually the feature has been stabilised in a newer Rust release and your toolchain is old; sometimes it is genuinely nightly-only."
tldr: "Update the toolchain: `rustup update stable` and rebuild — most E0658 errors are features stabilised after your rustc version. Check with `rustc --version`. If the feature is still unstable, rewrite the code without it, or use nightly (`rustup toolchain install nightly`, `cargo +nightly build`) with `#![feature(name)]` at the crate root."
keywords: rust error E0658 use of unstable library feature is unstable feature gate nightly rustup update stable rust-toolchain.toml #![feature] rust-version msrv
related: [rust-package-cannot-be-built-because-it-requires-rustc-or-newer, rust-e0599-no-method-named-found, rust-failed-to-select-a-version-for-the-requirement]
---
## What it means

New Rust features land first behind a *feature gate* and can only be used on the nightly compiler. When a feature is stabilised, it becomes available on stable starting with a specific release. E0658 means the compiler you're running considers the feature unstable. The message names the feature (and links a tracking issue), e.g. `use of unstable library feature 'is_some_and'` or, for language features, something like `` `let` expressions in this position are unstable ``.

Two very different situations produce it:

1. The feature is **stable in newer Rust** — your toolchain is just old (most common).
2. The feature is **still unstable** — you copied nightly-only code.

Check your compiler first:

```bash
rustc --version
cargo --version
```

## Fix 1: update the toolchain

```bash
rustup update stable
cargo clean   # optional
cargo build
```

`Option::is_some_and` from the example above, for instance, became stable in Rust 1.70. The tracking issue linked in the error shows whether and when a feature was stabilised.

If `rustc` doesn't change after updating, you're probably using a distro package (`apt install rustc`) instead of rustup, or a pinned toolchain:

```bash
which -a rustc
rustup show            # shows the active toolchain and why it was chosen
cat rust-toolchain.toml 2>/dev/null; cat rust-toolchain 2>/dev/null
```

A `rust-toolchain.toml` file in the project pins a version for everyone; bump its `channel` if the team agrees.

## Fix 2: the error is inside a dependency

If the path in the error is under `~/.cargo/registry`, a crate you depend on needs a newer compiler than you have. Either update Rust (Fix 1), or pin the dependency to an older version that supports your compiler:

```bash
cargo update -p some-crate --precise 1.2.3
```

Crates that declare `rust-version` in their `Cargo.toml` usually produce the clearer error "package cannot be built because it requires rustc X or newer" instead.

## Fix 3: rewrite without the unstable feature

If you need to stay on an older stable compiler, replace the newer API with an equivalent:

```rust
// instead of: config.is_some_and(|c| c.enabled)
if config.map_or(false, |c| c.enabled) { /* ... */ }

// or
if matches!(config, Some(c) if c.enabled) { /* ... */ }
```

## Fix 4: use nightly (only for genuinely unstable features)

```bash
rustup toolchain install nightly
cargo +nightly build
```

and enable the feature at the top of `main.rs` or `lib.rs`:

```rust
#![feature(some_feature)]
```

Adding `#![feature]` on stable fails with error E0554 ("`#![feature]` may not be used on the stable release channel"). Unstable features can change or be removed, so avoid them in libraries others depend on.

## Fix 5: CI uses an older Rust than your machine

If it builds locally but CI fails with E0658, the CI image has an older toolchain. Install a current stable in CI (for example with `rustup update stable` as a first step) or pin the same version in `rust-toolchain.toml` for both.
