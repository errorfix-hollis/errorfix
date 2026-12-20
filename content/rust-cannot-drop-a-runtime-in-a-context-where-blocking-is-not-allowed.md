---
error: "Cannot drop a runtime in a context where blocking is not allowed"
error_full: |
  thread 'tokio-runtime-worker' panicked at 'Cannot drop a runtime in a context where blocking is not allowed. This happens when a runtime is dropped from within an asynchronous context.'
cat: rust
description: "A Tokio runtime was created and then dropped inside async code that's already running on another runtime. Most often this is `reqwest::blocking` (which owns its own runtime) used inside `#[tokio::main]` or an async handler."
tldr: "Don't use blocking clients or `Runtime::new()` inside async code. Switch to the async API (`reqwest::Client` with `.await`), or move the blocking code into `tokio::task::spawn_blocking(move || ...)`."
keywords: rust tokio panic cannot drop a runtime in a context where blocking is not allowed dropped from within an asynchronous context reqwest blocking spawn_blocking tokio main
related: [rust-cannot-start-a-runtime-from-within-a-runtime, rust-there-is-no-reactor-running, rust-called-result-unwrap-on-an-err-value]
---
## What it means

Dropping a Tokio `Runtime` blocks the current thread while it shuts down its worker threads. Tokio forbids blocking inside an async task (it would stall the executor), so if the drop happens on a runtime worker thread, it panics with this message.

The runtime being dropped is usually not one you created on purpose. Libraries with a "blocking" API create a hidden runtime:

- `reqwest::blocking::Client` / `reqwest::blocking::get`
- other crates' `blocking` modules that wrap async code
- your own helper that calls `tokio::runtime::Runtime::new()` and `block_on`

It's the sibling of `Cannot start a runtime from within a runtime`, which happens when that hidden runtime is *started* rather than dropped.

## Fix 1: use the async API

```rust
// Panics inside #[tokio::main]
#[tokio::main]
async fn main() {
    let body = reqwest::blocking::get("https://example.com")
        .unwrap()
        .text()
        .unwrap();
    println!("{body}");
}
```

```rust
// Works
#[tokio::main]
async fn main() -> Result<(), reqwest::Error> {
    let body = reqwest::get("https://example.com").await?.text().await?;
    println!("{body}");
    Ok(())
}
```

Create one `reqwest::Client` and reuse it; you can then remove the `blocking` feature from `Cargo.toml` if nothing else needs it.

## Fix 2: run blocking code on the blocking thread pool

If you must call a blocking library (or can't change a function that builds its own runtime), move it off the async worker:

```rust
let body = tokio::task::spawn_blocking(|| {
    reqwest::blocking::get("https://example.com")?.text()
})
.await
.expect("blocking task panicked")?;
```

`spawn_blocking` threads aren't async contexts, so creating and dropping a runtime there is allowed.

## Fix 3: don't create runtimes in library helpers

A pattern like this panics when called from async code:

```rust
fn fetch_sync(url: &str) -> String {
    let rt = tokio::runtime::Runtime::new().unwrap();
    rt.block_on(async { /* ... */ String::new() })
}   // rt dropped here -> panic if we're inside a runtime
```

Make the function `async` and let callers `.await` it. If you need both, expose the async function and keep the sync wrapper only for non-async callers such as CLI `main` without `#[tokio::main]`.

## Fix 4: the runtime is stored in a struct

A struct that owns a `Runtime` (or a blocking client) and is dropped at the end of an async function panics the same way. Drop it inside `spawn_blocking`, or keep such objects out of async code entirely.

## Finding the culprit

Run with `RUST_BACKTRACE=1`. Look for frames like `reqwest::blocking::...` or `tokio::runtime::Runtime::drop` and the first frame from your own crate above them; that line is where the hidden runtime lives.
