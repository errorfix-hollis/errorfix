---
error: "error[E0004]: non-exhaustive patterns"
error_full: |
  error[E0004]: non-exhaustive patterns: `Direction::West` not covered
   --> src/main.rs:9:11
    |
  9 |     match dir {
    |           ^^^ pattern `Direction::West` not covered
cat: rust
description: "A match expression doesn't handle every possible value of the type. Rust requires matches to be exhaustive, so a missing enum variant, integer range, None, or slice shape is a compile error."
tldr: "Add an arm for each value the compiler lists as not covered, or add a catch-all `_ => ...` arm at the end. For `Option`/`Result` handle both `Some`/`None` (`Ok`/`Err`); for integers and strings you almost always need `_`."
keywords: rust error e0004 non-exhaustive patterns not covered match enum variant wildcard underscore option none integer range i32 min max non_exhaustive string slice
related: [rust-e0308-mismatched-types, rust-called-option-unwrap-on-a-none-value, rust-e0599-no-method-named-found]
---
## What it means

In Rust, a `match` must cover every value its input could have. The compiler checks this and lists the patterns you missed. This is a feature: when you add a new enum variant later, every `match` that doesn't handle it stops compiling until you decide what to do.

## Cause 1: an enum variant isn't handled

```rust
enum Direction { North, East, South, West }

fn turn(dir: Direction) -> &'static str {
    match dir {
        Direction::North => "up",
        Direction::East => "right",
        Direction::South => "down",
    }   // E0004: `Direction::West` not covered
}
```

Add the arm:

```rust
        Direction::West => "left",
```

Or group variants with `|`:

```rust
        Direction::East | Direction::West => "sideways",
```

Prefer listing variants explicitly over `_` for your own enums, so the compiler flags new variants later.

## Cause 2: Option or Result with one side missing

```rust
match map.get("key") {
    Some(v) => println!("{v}"),
}   // E0004: `None` not covered
```

Handle the other case, or use a construct that doesn't require it:

```rust
match map.get("key") {
    Some(v) => println!("{v}"),
    None => println!("missing"),
}

if let Some(v) = map.get("key") {
    println!("{v}");
}

let Some(v) = map.get("key") else {
    return;          // let-else (Rust 1.65+): must diverge
};
```

## Cause 3: matching on numbers, chars or strings

Integer and string types have too many values to list, so any match on them needs a catch-all:

```rust
match code {
    200 => "ok",
    404 => "not found",
    _ => "other",            // required
}

match cmd.as_str() {
    "start" => start(),
    "stop" => stop(),
    other => eprintln!("unknown command: {other}"),
}
```

Ranges count too: the compiler can verify `0..=9 | 10..=u8::MAX` covers all of `u8`, but for signed integers remember the negative values (`i32::MIN..=-1`).

## Cause 4: slices and tuples

```rust
match items.as_slice() {
    [] => println!("empty"),
    [one] => println!("one: {one}"),
}   // E0004: `&[_, _, ..]` not covered
```

Add a rest pattern:

```rust
    [first, rest @ ..] => println!("{first} and {} more", rest.len()),
```

For tuples, missing combinations are listed, e.g. `(true, false)` not covered. Add those arms or a `_` arm.

## Cause 5: #[non_exhaustive] enums from other crates

Some library enums (for example `std::io::ErrorKind`) are marked `#[non_exhaustive]`, meaning more variants may be added later. Outside the defining crate you must include a wildcard even if you listed every current variant:

```rust
match err.kind() {
    ErrorKind::NotFound => ...,
    ErrorKind::PermissionDenied => ...,
    _ => ...,
}
```

## Related: refutable pattern in let (E0005)

`let Some(x) = opt;` gives `error[E0005]: refutable pattern in local binding` for the same reason: `None` isn't covered. Use `if let`, `let ... else`, or `match`.
