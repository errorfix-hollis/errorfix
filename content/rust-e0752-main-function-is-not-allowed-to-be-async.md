---
error: "error[E0752]: `main` function is not allowed to be `async`"
error_full: |
  error[E0752]: `main` function is not allowed to be `async`
   --> src/main.rs:1:1
    |
  1 | async fn main() {
    | ^^^^^^^^^^^^^^^ `main` function is not allowed to be `async`
cat: rust
description: "Rust has no built-in async runtime, so the program entry point can't be an async fn. Use a runtime's main macro (such as #[tokio::main]) or call block_on from a normal main."
tldr: "Add Tokio with its macros: `cargo add tokio --features full` (or `--features macros,rt-multi-thread`), then put `#[tokio::main]` above `async fn main()`. Alternatively keep `fn main()` and run the future with a runtime's `block_on`."
keywords: rust e0752 main function is not allowed to be async tokio main macro attribute async-std main block_on futures executor runtime cargo add tokio features full macros rt-multi-thread
related: [rust-e0433-failed-to-resolve, rust-e0432-unresolved-import, rust-e0277-trait-bound-not-satisfied]
---
## What it means

An `async fn` doesn't run anything by itself; it returns a future that something has to poll. The standard library doesn't ship an executor, so the compiler refuses an `async fn main()`: nothing would drive it.

The fix is to choose a runtime. Its attribute macro rewrites your `async fn main` into a normal `fn main` that starts the runtime and blocks on your code.

## Fix 1: Tokio (most common)

```bash
cargo add tokio --features full
```

or in `Cargo.toml`:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

For example (this one also needs `cargo add reqwest`):

```rust
#[tokio::main]
async fn main() {
    let body = reqwest::get("https://example.com").await.unwrap().text().await.unwrap();
    println!("{body}");
}
```

`full` is convenient. For a smaller build, `#[tokio::main]` needs at least the `macros` feature plus a runtime: `rt-multi-thread` for the default multi-threaded runtime, or `rt` with `#[tokio::main(flavor = "current_thread")]`.

If you already have `#[tokio::main]` but get ``error[E0433]: cannot find `main` in `tokio` `` (older compilers: ``failed to resolve: could not find `main` in `tokio` ``), the `macros` feature is missing. A missing runtime feature produces a different message telling you which flavor needs which feature.

Returning errors works as usual:

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let text = tokio::fs::read_to_string("config.toml").await?;
    println!("{text}");
    Ok(())
}
```

## Fix 2: async-std (existing projects only)

`async-std` has been discontinued and its maintainers recommend [smol](https://github.com/smol-rs/smol) instead, so don't pick it for new code. If your project already uses it:

```toml
[dependencies]
async-std = { version = "1", features = ["attributes"] }
```

```rust
#[async_std::main]
async fn main() {
    println!("hello");
}
```

The `attributes` feature is required for the macro.

## Fix 3: keep a normal main and block_on

Useful when only part of the program is async, or you want explicit control.

With Tokio:

```rust
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        do_work().await;
    });
}
```

With the lightweight `futures` crate (no I/O reactor, so it won't run Tokio-based libraries like reqwest or tokio::fs):

```rust
fn main() {
    futures::executor::block_on(async {
        println!("hello");
    });
}
```

## Tests

The same rule applies to tests: a plain `#[test]` can't be `async`. Use `#[tokio::test]` (or `#[async_std::test]`):

```rust
#[tokio::test]
async fn fetches_data() {
    assert_eq!(compute().await, 42);
}
```

## Don't mix runtimes

Libraries built on Tokio (reqwest, sqlx with the tokio feature, axum, tonic) need a Tokio runtime. Running them under another executor can panic with "there is no reactor running, must be called from the context of a Tokio 1.x runtime". Pick the runtime your main libraries expect.
