---
error: "error[E0601]: `main` function not found in crate"
error_full: |
  error[E0601]: `main` function not found in crate `myapp`
   --> src/main.rs:12:2
    |
  12 | }
    |  ^ consider adding a `main` function to `src/main.rs`
cat: rust
description: "Cargo is compiling a binary target (`src/main.rs`, a file in `src/bin/`, or an example), and that file has no top-level `fn main()`. Either the function is missing, misnamed, nested inside something else, or the code was meant to be a library."
tldr: "Add `fn main() { }` at the top level of `src/main.rs` (not inside a `mod` or `impl`, and spelled lowercase). If the crate is a library, rename `src/main.rs` to `src/lib.rs`. Every file in `src/bin/` and `examples/` also needs its own `main`."
keywords: rust error e0601 main function not found in crate consider adding a main function src/main.rs lib.rs src/bin examples cargo binary target
related: [rust-could-not-find-cargo-toml, rust-e0425-cannot-find-value-in-this-scope, rust-e0432-unresolved-import]
---
## What it means

A Rust *binary* crate needs an entry point: a function named exactly `main` at the crate root. Cargo decides which files are binaries by convention:

- `src/main.rs` → binary with the package's name
- `src/bin/*.rs` and `src/bin/<name>/main.rs` → one extra binary each
- `examples/*.rs` → one example binary each
- `src/lib.rs` → the library (no `main` needed)

If any of these binary roots lacks a top-level `main`, you get E0601. The error message names the crate and the file it expected `main` in.

## Cause 1: `main` is missing or misspelled

```rust
// Wrong
fn Main() { }
fn start() { }

// Right
fn main() {
    println!("hello");
}
```

Async runtimes still need a `main`, just with an attribute:

```rust
#[tokio::main]
async fn main() {
    // ...
}
```

If you forget the `#[tokio::main]` attribute, the error is different (`main function is not allowed to be async`), but removing `main` while refactoring to async often triggers E0601.

## Cause 2: `main` is not at the top level

`main` must be a free function in the crate root file, not inside a module, `impl` block or another function:

```rust
// Wrong: main is inside a module
mod app {
    fn main() { }
}

// Right
mod app {
    pub fn run() { }
}

fn main() {
    app::run();
}
```

A missing closing brace earlier in the file can also swallow `main` into a previous block. If the error points at the last `}` of the file, check your brace balance.

## Cause 3: the crate should be a library

If you are writing a library (only types and functions for others to use), the root file must be `src/lib.rs`:

```bash
git mv src/main.rs src/lib.rs
cargo build
```

New projects: `cargo new --lib mylib` creates `lib.rs`, while `cargo new myapp` creates a binary with `main.rs`. A package can have both: put shared code in `lib.rs` and call it from `main.rs` with `use mypackage::...;` (the package name with `-` replaced by `_`).

## Cause 4: a helper file ended up in `src/bin/` or `examples/`

Every `.rs` file directly in `src/bin/` is compiled as its own program. Putting a shared helper there (e.g. `src/bin/utils.rs`) makes Cargo treat it as a binary without `main`. Move shared code to `src/lib.rs` or a module, or use the directory form:

```
src/bin/tool/main.rs     # the binary
src/bin/tool/utils.rs    # module of that binary: `mod utils;` in main.rs
```

The same applies to `examples/`.

## Cause 5: `main` is behind a `cfg` that's off

```rust
#[cfg(feature = "cli")]
fn main() { }
```

Building without that feature removes `main`. Provide a fallback, or mark the binary in `Cargo.toml` with `required-features = ["cli"]` so Cargo skips it when the feature is off:

```toml
[[bin]]
name = "mytool"
path = "src/main.rs"
required-features = ["cli"]
```

## Check which targets Cargo sees

```bash
cargo build --verbose 2>&1 | grep -- '--crate-type bin'
```

This shows every binary target being compiled, so you can spot the unexpected one.
