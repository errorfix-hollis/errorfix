---
error: "error[E0063]: missing field in initializer of struct"
error_full: |
  error[E0063]: missing field `tls` in initializer of `Config`
  error[E0063]: missing fields `port` and `verbose` in initializer of `Config`
cat: rust
description: "You created a struct without giving every field a value; Rust has no implicit defaults. Add the missing fields, or derive Default and end the literal with ..Default::default()."
tldr: "Set the fields named in the error. For an `Option` field that isn't needed, write `tls: None`. To fill in the rest automatically, add `#[derive(Default)]` to the struct and end the literal with `..Default::default()`."
keywords: rust e0063 missing field in initializer of struct missing fields default derive struct update syntax option none constructor new
related: [rust-e0277-trait-bound-not-satisfied, rust-e0308-mismatched-types, rust-borrow-of-moved-value]
---
## What it means

A struct literal must give each field a value exactly once. Rust doesn't fill in `null`, zero or anything else by itself:

```rust
struct Config {
    host: String,
    port: u16,
    verbose: bool,
}

let c = Config { host: "localhost".to_string() };
// error[E0063]: missing fields `port` and `verbose` in initializer of `Config`
```

The error often appears after someone adds a field to an existing struct, or after a dependency update: every place that builds the struct must be updated.

## Fix 1: add the missing fields

```rust
let c = Config {
    host: "localhost".to_string(),
    port: 8080,
    verbose: false,
};
```

`Option` fields aren't optional in a literal either. Write `None` explicitly:

```rust
let c = Config { host: "localhost".to_string(), tls: None };
```

The same rule applies to enum variants with named fields, such as `Msg::Move { x: 1, y: 2 }`.

## Fix 2: derive Default for the rest

```rust
#[derive(Debug, Default)]
struct Config {
    host: String,
    port: u16,
    verbose: bool,
}

let c = Config {
    host: "localhost".to_string(),
    ..Default::default()
};
```

`..Default::default()` goes last, without a comma after it. The derived values are `0` for numbers, `false` for `bool`, an empty `String`, and `None` for `Option`. In this example `port` becomes `0`, which is probably not what you want. Implement the trait yourself for sensible defaults:

```rust
impl Default for Config {
    fn default() -> Self {
        Self { host: "localhost".to_string(), port: 8080, verbose: false }
    }
}
```

Without `Default` on the struct, you get `E0277: the trait bound Config: Default is not satisfied`.

## Fix 3: copy the rest from another value

The part after `..` can be any value of the same struct:

```rust
let c = Config { port: 9090, ..base };
```

This *moves* fields that aren't `Copy`, such as `String`, out of `base`. If you use `base` afterwards, you get `E0382: borrow of partially moved value`. Derive `Clone` and write `..base.clone()` instead.

## Fix 4: add a constructor

If the struct is built in many places, collect the defaults in one function. The next new field then needs only one change:

```rust
impl Config {
    fn new(host: impl Into<String>) -> Self {
        Self { host: host.into(), port: 8080, verbose: false }
    }
}

let c = Config::new("localhost");
```

## Similar errors

- **`cannot construct C with struct literal syntax due to private fields`**: the struct is from another module and has private fields, so you can't write a literal at all. `..Default::default()` doesn't help here (it fails with `E0451`). Use the type's constructor, such as `C::new(...)` or `C::default()`.
- **`E0027: pattern does not mention field`**: the same idea when destructuring. Add `..` to ignore the others: `let Config { host, .. } = c;`.
