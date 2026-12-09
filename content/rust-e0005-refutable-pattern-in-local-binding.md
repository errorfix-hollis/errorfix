---
error: "error[E0005]: refutable pattern in local binding"
error_full: |
  error[E0005]: refutable pattern in local binding
   --> src/main.rs:3:9
    |
  3 |     let Some(x) = maybe_number;
    |         ^^^^^^^ pattern `None` not covered
    |
    = note: `let` bindings require an "irrefutable pattern", like a `struct` or an `enum` with only one variant
  help: you might want to use `let else` to handle the variant that isn't matched
    |
  3 |     let Some(x) = maybe_number else { todo!() };
    |                                ++++++++++++++++
cat: rust
description: "A plain `let` needs a pattern that always matches. Patterns like `Some(x)`, `Ok(v)` or one enum variant can fail, so Rust rejects them. Handle the other cases with `let else`, `if let`, `match` or `?`."
tldr: "Use `let Some(x) = opt else { return; };` (let-else, Rust 1.65+), `if let Some(x) = opt { ... }`, a `match` with all variants, or for Results/Options in a function returning them, `let x = opt?;`. If the value can't fail, use `.unwrap()`/`.expect(\"why\")` only when you're sure."
keywords: rust error e0005 refutable pattern in local binding pattern none not covered let else if let match irrefutable pattern for loop pattern option result enum variant
related: [rust-e0004-non-exhaustive-patterns, rust-called-option-unwrap-on-a-none-value, rust-e0308-mismatched-types]
---
## What it means

`let PATTERN = value;` has no "else" branch, so the pattern must match every possible value (an *irrefutable* pattern), like a variable name, a tuple or a struct. `Some(x)` doesn't match `None`, `Ok(v)` doesn't match `Err(_)`, and `Shape::Circle(r)` doesn't match other variants. The compiler lists which values aren't covered.

The same error appears in function parameters, `for` loop patterns and closure parameters, which also need irrefutable patterns.

## Fix 1: let-else (bind or leave the function)

Stable since Rust 1.65. The `else` block must diverge (`return`, `break`, `continue`, `panic!`):

```rust
fn port(cfg: &Config) -> u16 {
    let Some(p) = cfg.port else {
        return 8080;
    };
    p
}
```

Works with any refutable pattern:

```rust
let Ok(n) = input.trim().parse::<u32>() else {
    eprintln!("not a number: {input}");
    return;
};
```

## Fix 2: if let / while let

When the code only runs in the matching case:

```rust
if let Some(user) = users.get(id) {
    println!("{}", user.name);
}

while let Some(job) = queue.pop() {
    run(job);
}
```

## Fix 3: match every case

```rust
let x = match maybe_number {
    Some(n) => n,
    None => 0,
};
```

For simple defaults, the combinators are shorter: `maybe_number.unwrap_or(0)`, `.unwrap_or_default()`, `.unwrap_or_else(|| compute())`.

## Fix 4: propagate with ?

In a function returning `Option` or `Result`, let the caller handle failure:

```rust
fn first_word_len(s: &str) -> Option<usize> {
    let w = s.split_whitespace().next()?;
    Some(w.len())
}

fn load() -> Result<Config, Box<dyn std::error::Error>> {
    let text = std::fs::read_to_string("config.toml")?;
    Ok(parse(&text)?)
}
```

## Fix 5: for loops and closure parameters

```rust
let items = vec![Some(1), None, Some(3)];
for Some(n) in &items { }   // E0005: pattern `&None` not covered
```

Filter instead:

```rust
for n in items.iter().flatten() {
    println!("{n}");
}
// or
for item in &items {
    let Some(n) = item else { continue };
    println!("{n}");
}
```

## Fix 6: the value really can't fail

If you know the case is impossible, say so explicitly:

```rust
let n = maybe_number.expect("config validated at startup");
```

This panics at runtime if you're wrong, so prefer the fixes above for user input or I/O.

## Single-variant enums

An enum with only one variant (or a struct) is irrefutable, so `let Wrapper(inner) = w;` compiles. If you add a second variant later, every such `let` becomes E0005, so the compiler shows you all places to update.
