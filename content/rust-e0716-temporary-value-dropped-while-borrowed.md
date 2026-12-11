---
error: "error[E0716]: temporary value dropped while borrowed"
error_full: |
  error[E0716]: temporary value dropped while borrowed
   --> src/main.rs:2:13
    |
  2 |     let s = String::from("hello").as_str();
    |             ^^^^^^^^^^^^^^^^^^^^^         - temporary value is freed at the end of this statement
    |             |
    |             creates a temporary value which is freed while still in use
  3 |     println!("{s}");
    |               --- borrow later used here
    |
    = note: consider using a `let` binding to create a longer lived value
cat: rust
description: "You took a reference into a value that was never stored in a variable, so it's a temporary that gets dropped at the end of the statement. The reference is used later, after the temporary is gone."
tldr: "Bind the temporary to its own variable first, then borrow from it: `let owned = String::from(\"hello\"); let s = owned.as_str();`. Or keep the owned value instead of the reference (`let s = String::from(\"hello\");`)."
keywords: rust error e0716 temporary value dropped while borrowed creates a temporary value which is freed while still in use consider using a let binding to create a longer lived value as_str lock unwrap borrow checker
related: [rust-e0597-borrowed-value-does-not-live-long-enough, rust-e0515-cannot-return-reference-to-local-variable, rust-borrow-of-moved-value]
---
## What it means

An expression like `String::from("hello")` produces a value. If you don't assign it to a variable, it's a *temporary*, and Rust drops it at the end of the enclosing statement (the `;`). Calling a method that returns a reference into it (`.as_str()`, `.as_slice()`, `.iter()`, `.lock().unwrap()`, `&foo()[..]`) gives you a reference to something that's about to be freed. Using that reference on a later line is rejected with E0716.

The compiler's note says it all: *consider using a `let` binding to create a longer lived value*.

## Fix 1: give the temporary a name

```rust
// Error
let s = String::from("hello").as_str();
println!("{s}");

// Fixed: the String lives as long as `owned`
let owned = String::from("hello");
let s = owned.as_str();
println!("{s}");
```

Often you don't need the borrowed form at all; just keep the owned `String` and pass `&owned` where a `&str` is expected.

## Fix 2: method chains that return borrows

Same pattern with paths, collections and formatting:

```rust
// Error: the PathBuf from join() is a temporary
let p = std::env::current_dir().unwrap().join("data").as_path();

// Fixed
let dir = std::env::current_dir().unwrap().join("data");
let p = dir.as_path();
```

```rust
// Error: format! creates a temporary String
let parts: Vec<&str> = format!("{a},{b}").split(',').collect();  // error E0716
// Fixed
let joined = format!("{a},{b}");
let parts: Vec<&str> = joined.split(',').collect();
```

## Fix 3: Mutex and RefCell guards

```rust
// Error: the guard from lock() is dropped at the end of the statement
let v = data.lock().unwrap().get(0);

// Fixed: keep the guard alive while you use the reference
let guard = data.lock().unwrap();
let v = guard.get(0);

// Or copy/clone the value out so you don't need the guard
let v = data.lock().unwrap().get(0).cloned();
```

Keep the guard's scope short (a block `{ ... }`) so you don't hold the lock longer than needed.

## Fix 4: struct fields holding references

```rust
struct Config<'a> { name: &'a str }

// Error: the String is a temporary
let cfg = Config { name: &std::env::var("NAME").unwrap() };
use_config(&cfg);
```

Either bind the `String` first, or make the field owned (`name: String`), which is usually simpler for config-like structs.

## Temporary lifetime extension

Rust does extend a temporary's life in a few direct cases, e.g. `let s = &String::from("x");` compiles, because the `&` is applied directly in the `let`. Extension does not apply when the reference comes back from a *method call* on the temporary (`.as_str()`, `.split()`, `.get()`), which is why those error. When in doubt, add a `let`.

## Related

If the reference outlives a *named* variable (e.g. it escapes a block), you get [E0597 borrowed value does not live long enough](/rust/rust-e0597-borrowed-value-does-not-live-long-enough/) instead.
