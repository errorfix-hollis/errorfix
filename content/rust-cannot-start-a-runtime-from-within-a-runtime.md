---
error: "Cannot start a runtime from within a runtime. This happens because a function (like `block_on`) attempted to block the current thread while the thread is being used to drive asynchronous tasks."
error_full: |
  thread 'tokio-runtime-worker' panicked at 'Cannot start a runtime from within a runtime. This happens because a function (like `block_on`) attempted to block the current thread while the thread is being used to drive asynchronous tasks.'
cat: rust
description: "Code already running inside a Tokio runtime tried to block on a future, by calling Runtime::block_on, Handle::block_on, creating a new runtime, or using a blocking client like reqwest::blocking. Tokio panics because that would stall its worker thread."
tldr: "Inside async code, `.await` the future instead of calling `block_on`. Run blocking/sync code with `tokio::task::spawn_blocking(move || ...).await`. Don't use `reqwest::blocking` inside `#[tokio::main]`; use the async `reqwest::Client`. As a last resort on the multi-thread runtime: `tokio::task::block_in_place(|| Handle::current().block_on(fut))`."
keywords: rust tokio cannot start a runtime from within a runtime block_on attempted to block the current thread drive asynchronous tasks reqwest blocking spawn_blocking block_in_place Handle current panic
related: [rust-there-is-no-reactor-running, rust-e0752-main-function-is-not-allowed-to-be-async, rust-called-result-unwrap-on-an-err-value]
---
## What it means

A Tokio worker thread runs many async tasks by switching between them at each `.await`. `block_on` parks the *current* thread until a future finishes. If that thread is itself a runtime thread, every other task on it stops, and it can deadlock. Tokio detects this and panics with this message instead.

The panic is the opposite of `there is no reactor running`: that one means you're *outside* a runtime when you need one; this one means you're *inside* one and tried to start or block on another.

## Cause 1: calling block_on inside async code

```rust
#[tokio::main]
async fn main() {
    let rt = tokio::runtime::Runtime::new().unwrap();
    let data = rt.block_on(fetch());   // panics
}
```

### Fix 1: just await

```rust
#[tokio::main]
async fn main() {
    let data = fetch().await;
}
```

If the `block_on` is buried in a sync helper that async code calls, make the helper `async` and await it all the way up.

## Cause 2: reqwest::blocking (or another blocking client) inside Tokio

`reqwest::blocking` starts its own internal runtime. Using it from an async function, or from `#[tokio::main]`, triggers this panic, or the related "Cannot drop a runtime in a context where blocking is not allowed" panic when the client is dropped.

### Fix 2: use the async client

```rust
let client = reqwest::Client::new();
let body = client.get(url).send().await?.text().await?;
```

The same applies to other crates that offer a "blocking" wrapper around async code.

## Cause 3: sync code that has to call async code

Some APIs force a sync callback (a trait method, a library hook). If that callback runs on a runtime thread, you can't `block_on` there directly.

### Fix 3a: move the sync code to a blocking thread

```rust
let handle = tokio::runtime::Handle::current();
let result = tokio::task::spawn_blocking(move || {
    // this runs on Tokio's blocking pool, not a worker thread
    handle.block_on(fetch())
})
.await?;
```

Calling `Handle::block_on` from a `spawn_blocking` thread is allowed.

### Fix 3b: block_in_place (multi-thread runtime only)

```rust
let data = tokio::task::block_in_place(|| {
    tokio::runtime::Handle::current().block_on(fetch())
});
```

`block_in_place` tells Tokio to move other tasks off this worker first. It **panics on the current-thread runtime**, which is what `#[tokio::test]` and `#[tokio::main(flavor = "current_thread")]` use by default. In tests, use `#[tokio::test(flavor = "multi_thread")]` if you rely on it.

## Cause 4: a library creates its own runtime

If a dependency calls `Runtime::new().block_on(...)` internally and you call it from async code, you get the panic from inside the library. Options: check whether it has an async API, or call it from `spawn_blocking` as in Fix 3a.

## Related panic: dropping a runtime

```
Cannot drop a runtime in a context where blocking is not allowed.
```

This happens when a `Runtime` you created is dropped inside async code. Avoid creating runtimes inside async functions at all; if you must, drop them from a `spawn_blocking` thread or use `shutdown_background()`.

## Rule of thumb

Use exactly one runtime, created at the top (`#[tokio::main]`). Async code awaits; blocking code goes into `spawn_blocking`; `block_on` is only for the boundary between sync `main` and the async world.
