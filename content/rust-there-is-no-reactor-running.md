---
error: "there is no reactor running, must be called from the context of a Tokio 1.x runtime"
error_full: |
  thread 'main' panicked at src/main.rs:8:5:
  there is no reactor running, must be called from the context of a Tokio 1.x runtime
  note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
cat: rust
description: "Code that needs Tokio's I/O driver or timer (tokio::spawn, TcpStream, tokio::time::sleep, reqwest, sqlx, ...) ran on a thread with no Tokio runtime: outside #[tokio::main], in a plain std::thread, under a different executor, or with a different major version of Tokio."
tldr: "Run async code inside a Tokio runtime: `#[tokio::main] async fn main()` (needs tokio features `macros` and `rt-multi-thread`), `#[tokio::test]` for tests. From a std::thread, pass a `tokio::runtime::Handle` and use `handle.spawn(...)` / `handle.block_on(...)`. Don't run Tokio-based crates under `futures::executor::block_on` or async-std. Check `cargo tree -i tokio` for mixed Tokio versions."
keywords: rust tokio there is no reactor running must be called from the context of a tokio 1.x runtime panic tokio main tokio test spawn handle block_on reqwest sqlx async-std futures executor cargo tree
related: [rust-e0752-main-function-is-not-allowed-to-be-async, rust-called-result-unwrap-on-an-err-value, rust-failed-to-select-a-version-for-the-requirement]
---
## What it means

Tokio's sockets, timers and `tokio::spawn` don't work on their own: they register with a *runtime* (the reactor/driver) found through thread-local context. Inside `#[tokio::main]`, `#[tokio::test]`, `Runtime::block_on` or a task spawned on the runtime, that context exists. Anywhere else, the first call that needs it panics with this message.

## Cause 1: no runtime at all

```rust
fn main() {
    let handle = tokio::spawn(async { 1 });   // panics: no runtime
}
```

Make `main` async with the Tokio macro:

```rust
#[tokio::main]
async fn main() {
    let handle = tokio::spawn(async { 1 });
    println!("{}", handle.await.unwrap());
}
```

```toml
[dependencies]
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

Or build a runtime yourself, useful when only part of a program is async:

```rust
fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async {
        // async code here
    });
}
```

Tests need `#[tokio::test]` instead of `#[test]`.

## Cause 2: a plain std::thread

Threads you create with `std::thread::spawn` don't inherit the runtime context:

```rust
#[tokio::main]
async fn main() {
    std::thread::spawn(|| {
        tokio::spawn(async { /* ... */ });    // panics on this thread
    });
}
```

Capture a `Handle` and use it on the other thread:

```rust
#[tokio::main]
async fn main() {
    let handle = tokio::runtime::Handle::current();
    std::thread::spawn(move || {
        handle.spawn(async { /* ... */ });
        // or wait for a result: handle.block_on(async { ... })
    });
}
```

`let _guard = handle.enter();` also sets the context for the current thread until the guard is dropped. The same applies to callbacks from C libraries, GUI frameworks and thread pools such as rayon.

## Cause 3: a different executor

```rust
fn main() {
    futures::executor::block_on(async {
        reqwest::get("https://example.com").await;   // panics
    });
}
```

`futures::executor::block_on`, `async-std` and `smol` can poll futures, but they don't provide Tokio's reactor. Libraries built on Tokio (reqwest, hyper, sqlx with a tokio runtime feature, axum, tonic, tokio-postgres) need a Tokio runtime. Use `#[tokio::main]`, or choose crate features that match your executor where the crate offers them.

## Cause 4: two Tokio major versions

The message says "Tokio 1.x" because each major version has its own runtime. An old dependency built on Tokio 0.2 or 0.3 (e.g. an old reqwest/hyper version) can't use a Tokio 1 runtime, and vice versa. Find duplicates:

```bash
cargo tree -i tokio
```

If more than one version appears, upgrade the dependency that pulls in the old one so everything uses tokio 1.

## Cause 5: creating Tokio objects in a static or before the runtime

`lazy_static`/`once_cell` initialisers, `Default` impls or constructors that create a `TcpListener`, `tokio::time::interval` or a client that spawns background tasks can run before the runtime exists or on a non-runtime thread. Create them inside async code instead, or construct them with a handle entered.

## Related panic

`Cannot start a runtime from within a runtime` is the opposite problem: calling `Runtime::block_on` (or `Handle::block_on`) from inside async code that's already running on Tokio. Inside async code just `.await`; for blocking work use `tokio::task::spawn_blocking`.
