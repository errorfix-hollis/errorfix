---
error: "error[E0252]: the name `X` is defined multiple times"
error_full: |
  error[E0252]: the name `Result` is defined multiple times
   --> src/main.rs:2:5
    |
  1 | use std::fmt::Result;
    |     ---------------- previous import of the type `Result` here
  2 | use std::io::Result;
    |     ^^^^^^^^^^^^^^^ `Result` reimported here
    |
    = note: `Result` must be defined only once in the type namespace of this module
cat: rust
description: "Two `use` declarations bring the same name into one module, so Rust can't tell which one you mean. Rename one with `as`, import the parent module instead, or remove the duplicate. Here's each fix."
tldr: "Rename one import: `use std::io::Result as IoResult;`, or import the module and qualify: `use std::fmt; use std::io;` then `fmt::Result` / `io::Result`. If it's the same item imported twice, delete one `use`. For glob conflicts (`use a::*; use b::*;`), import the conflicting name explicitly."
keywords: rust e0252 name is defined multiple times use import as rename alias reimported type namespace std fmt result io result glob import e0255 e0428
related: [rust-e0432-unresolved-import, rust-e0433-failed-to-resolve, rust-e0412-cannot-find-type-in-this-scope]
---
## What it means

Each module has namespaces (types, values, macros). Within one namespace a name can refer to one item only. `E0252` means two `use` declarations import different items under the same name, like `std::fmt::Result` and `std::io::Result`, or `std::fmt::Error` and `std::io::Error`.

Related errors:
- `E0255`: an import clashes with an item you *define* in the same module (`use foo::Config;` plus `struct Config`).
- `E0428`: you defined the same item twice.

## Fix 1: rename one import with `as`

```rust
use std::fmt::Result;
use std::io::Result as IoResult;

fn fmt_it() -> Result { Ok(()) }
fn read_it() -> IoResult<()> { Ok(()) }
```

Common renames: `use std::io::Error as IoError;`, `use serde_json::Value as JsonValue;`.

## Fix 2: import the module, qualify the name

Often clearer when both are used a lot:

```rust
use std::{fmt, io};

impl fmt::Display for Thing {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "thing")
    }
}

fn load() -> io::Result<String> {
    std::fs::read_to_string("data.txt")
}
```

This is the convention in the standard library docs for `fmt::Result` and `io::Result`.

## Fix 3: two structs with the same name from different modules

Common after an IDE auto-import or a merge:

```rust
use crate::models::User;
use crate::db::User;      // a different struct with the same name -> E0252
```

Decide which `User` this module means; keep that `use` and rename or qualify the other (`crate::db::User` at the use site). If both lines import the exact same item, delete one. rust-analyzer and `cargo clippy` also flag unused imports, which helps clean up.

## Fix 4: glob imports

Two glob imports (`use a::*; use b::*;`) may both export the same name. That is not E0252: Rust only reports an ambiguity (`E0659`) when you actually use that name. An explicit import always takes precedence over names from globs, so resolve it by naming the one you want:

```rust
use std::fmt::*;
use std::io::*;
use std::io::Result;     // explicit import wins over both globs
```

Better still, avoid wide globs outside of preludes and test modules.

## Fix 5: name clashes with your own items (E0255)

```rust
use crate::config::Config;
struct Config;            // E0255
```

Rename one side: `use crate::config::Config as AppConfig;`, or move your struct into its own module.

## Traits imported only for their methods

If you import two traits with the same name just to call their methods (e.g. `std::fmt::Write` and `std::io::Write`), rename one to `_`:

```rust
use std::fmt::Write as _;
use std::io::Write;
```

`as _` brings the trait's methods into scope without binding its name, so there's nothing to clash.
