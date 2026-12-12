---
error: "error[E0117]: only traits defined in the current crate can be implemented for types defined outside of the crate"
error_full: |
  error[E0117]: only traits defined in the current crate can be implemented for types defined outside of the crate
   --> src/main.rs:3:1
    |
  3 | impl fmt::Display for Vec<u8> {
    | ^^^^^^^^^^^^^^^^^^^^^^-------
    | |                     |
    | |                     `Vec` is not defined in the current crate
    | impl doesn't use only types from inside the current crate
    |
    = note: define and implement a trait or new type instead
cat: rust
description: "Rust's orphan rule: you can implement a trait for a type only if your crate defines the trait or the type. Implementing a foreign trait (Display, Serialize, From) for a foreign type (Vec, String, a type from another crate) is rejected."
tldr: "Wrap the foreign type in your own newtype and implement the trait on that: `struct Bytes(Vec<u8>); impl fmt::Display for Bytes { ... }`. Or define your own trait (an extension trait) and implement it for the foreign type. For serde, use `#[serde(with = \"...\")]` or a remote derive instead of implementing Serialize for the foreign type."
keywords: rust e0117 only traits defined in the current crate can be implemented for types defined outside of the crate orphan rule newtype pattern extension trait impl display for vec coherence e0116
related: [rust-e0277-trait-bound-not-satisfied, rust-e0599-no-method-named-found, rust-e0412-cannot-find-type-in-this-scope]
---
## What it means

The *orphan rule* (part of trait coherence) guarantees that there's at most one implementation of a trait for a type across all crates. If both `std::fmt::Display` and `Vec<T>` live outside your crate, another crate could write the same impl, and Rust couldn't pick between them. So `impl ForeignTrait for ForeignType` is not allowed.

Allowed:

- `impl MyTrait for Vec<u8>` (your trait)
- `impl Display for MyType` (your type)
- `impl From<MyType> for String` (a local type appears as a type parameter of the trait, in the right position)

Not allowed:

- `impl Display for Vec<u8>`
- `impl Serialize for chrono::NaiveDate` (in your crate)
- `impl From<String> for Vec<u8>`

Wrapping in a reference or `Box` doesn't help: `impl Display for &Vec<u8>` is still foreign.

## Fix 1: the newtype pattern

Wrap the foreign type in a tuple struct you own:

```rust
use std::fmt;

struct Hex(Vec<u8>);

impl fmt::Display for Hex {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        for b in &self.0 {
            write!(f, "{:02x}", b)?;
        }
        Ok(())
    }
}

fn main() {
    println!("{}", Hex(vec![0xde, 0xad, 0xbe, 0xef]));
}
```

A newtype has no runtime cost. To use the inner type's methods transparently, implement `Deref`, or add `AsRef`/`From` conversions:

```rust
impl From<Vec<u8>> for Hex {
    fn from(v: Vec<u8>) -> Self { Hex(v) }
}
```

## Fix 2: an extension trait

If you just want to add methods to a foreign type, define your own trait:

```rust
trait HexExt {
    fn to_hex(&self) -> String;
}

impl HexExt for [u8] {
    fn to_hex(&self) -> String {
        self.iter().map(|b| format!("{:02x}", b)).collect()
    }
}

let s = vec![1u8, 2, 255].to_hex();   // "0102ff"
```

Callers must `use` the trait to call the method.

## Fix 3: serde for a foreign type

You can't `impl Serialize for OtherCrateType`. Instead:

```rust
#[derive(Serialize)]
struct Event {
    #[serde(with = "my_date_format")]
    date: other_crate::Date,
}
```

where `my_date_format` is a module with `serialize`/`deserialize` functions. Serde also supports `#[serde(remote = "...")]` to mirror a foreign struct's definition. Many crates have a `serde` feature flag that ships the impls; check the crate's `Cargo.toml` features first.

## Fix 4: implement it in the crate that owns the type

In a workspace, if both the trait and type are yours but in different crates, put the impl in the crate that defines either the trait or the type. Feature-gate it if that crate shouldn't always depend on the other.

## Related: E0116

`impl Vec<u8> { fn foo(&self) {} }` (an inherent impl, without a trait) gives `E0116: cannot define inherent impl for a type outside of the crate where the type is defined`. The fixes are the same: newtype or extension trait.
