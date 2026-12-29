---
error: "error[E0423]: expected value, found struct"
error_full: |
  error[E0423]: expected value, found struct `Foo`
  error[E0423]: expected function, tuple struct or tuple variant, found struct `Foo`
  error[E0423]: expected function, found macro `println`
  error[E0423]: cannot find value `Foo` in this scope
  error[E0423]: cannot find function, tuple struct or tuple variant `Foo` in this scope
cat: rust
description: "You used the name of a type, trait or macro where Rust needs a value or function. Build structs with Foo { field: value } or Foo::new(), and call macros with an exclamation mark."
tldr: "A struct with named fields is created with braces: `Foo { a: 1 }`, not `Foo(1)` or `Foo`. For types like `String` and `Vec`, call a constructor: `String::new()`, `Vec::new()`. For macros add `!`: `println!(\"hi\")`. To convert numbers, write `x as i32`, not `i32(x)`."
keywords: rust e0423 expected value found struct expected function tuple struct or tuple variant found struct macro println builtin type cannot find value in this scope private fields
related: [rust-e0425-cannot-find-value-in-this-scope, rust-e0063-missing-fields-in-initializer, rust-e0603-struct-is-private]
---
## What it means

Rust keeps types, values and macros in separate namespaces. The name you wrote exists, but as something else: a struct, a trait, a built-in type or a macro. The compiler tells you what it is.

The wording depends on your compiler. Rust 1.85 says `expected value, found struct Foo`. Rust 1.101 says `cannot find value Foo in this scope`, followed by `a struct named Foo exists in another namespace`. It's the same error with the same fixes.

## Cause 1: a struct with named fields called like a function

```rust
struct Foo { a: i32 }

let f = Foo(1);        // E0423
let f = Foo { a: 1 };  // OK
```

Parentheses only work for tuple structs:

```rust
struct Meters(i32);
let m = Meters(3);     // OK
```

If you want a function-style call, write a constructor:

```rust
impl Foo {
    fn new(a: i32) -> Self {
        Self { a }
    }
}
let f = Foo::new(1);
```

You'll get the same error when you pass the struct as a function, for example `.map(Foo)`. Use a closure: `.map(|a| Foo { a })`.

## Cause 2: a type name used as a value

```rust
let s = String;          // E0423
let s = String::new();   // OK

let v = Vec(1);          // E0423
let v = vec![1];         // OK
```

If you meant to declare a type, use a colon: `let x: u32 = 5;`.

## Cause 3: converting numbers like in Python or Go

```rust
let n = i32(3.7);        // E0423
let n = 3.7_f64 as i32;  // OK, gives 3
```

`as` cuts off the decimals. For integers that might not fit, use `i32::try_from(x)`, which returns a `Result`.

## Cause 4: a macro without the exclamation mark

```rust
println("hi");           // E0423
println!("hi");          // OK
```

This also applies to `vec!`, `format!`, `panic!` and `assert_eq!`.

## Cause 5: an enum without a variant

```rust
enum Shape { Circle(f64), Square(f64) }

let s = Shape;               // E0423
let s = Shape::Circle(1.0);  // OK
```

## Cause 6: a tuple struct with private fields

```
error[E0423]: cannot initialize a tuple struct which contains private fields
```

The struct is visible, but its field isn't, so you can't build it from another module:

```rust
mod units {
    pub struct Meters(i32);
    impl Meters {
        pub fn new(n: i32) -> Meters { Meters(n) }
    }
}

let m = units::Meters(3);       // E0423
let m = units::Meters::new(3);  // OK
```

If it's your own code, you can make the field public instead: `pub struct Meters(pub i32);`. If it comes from a crate, look in its documentation for a constructor such as `new`, `from` or `builder`.

## Cause 7: a type alias called as a constructor

```rust
struct Meters(i32);
type Distance = Meters;

let d = Distance(3);     // E0423
let d = Meters(3);       // OK
```

An alias of a tuple struct can be used as a type, but not called like a function.

## More help

```bash
rustc --explain E0423
```
