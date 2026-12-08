---
error: "error: could not find `Cargo.toml` in `...` or any parent directory"
error_full: |
  error: could not find `Cargo.toml` in `/home/me/projects` or any parent directory
cat: rust
description: "Cargo commands work on a package, defined by a `Cargo.toml` file. Cargo searched the current directory and every parent and found none, so you are either in the wrong folder or the project was never initialized with Cargo."
tldr: "`cd` into the project folder that contains `Cargo.toml` (check with `ls Cargo.toml`), or pass it explicitly: `cargo build --manifest-path path/to/Cargo.toml`. For a new project run `cargo new myapp` or `cargo init` in an existing folder. For a single file, use `rustc main.rs`."
keywords: rust cargo error could not find Cargo.toml in or any parent directory cargo run cargo build manifest-path cargo new cargo init rust-analyzer linkedProjects workspace vscode
related: [rust-e0463-cant-find-crate, rust-linker-cc-not-found, rust-e0432-unresolved-import]
---
## What it means

`cargo build`, `cargo run`, `cargo test` and most other Cargo commands need a package manifest, `Cargo.toml`. Cargo starts in the current directory and walks up through parent directories looking for one. The path in the message is where it started; nothing was found up to the filesystem root.

Check where you are:

```bash
pwd
ls
find . -name Cargo.toml -maxdepth 3
```

## Fix 1: you're in the wrong directory

The most common case: you opened a terminal in the parent folder, or `cargo new` created a subfolder you haven't entered yet:

```bash
cargo new hello
cargo run            # error: you're still outside hello/
cd hello
cargo run            # works
```

Or point Cargo at the manifest without changing directory:

```bash
cargo run --manifest-path hello/Cargo.toml
```

## Fix 2: the project has no Cargo.toml yet

If you have `.rs` files but never used Cargo, create a package in that folder:

```bash
cargo init           # current directory; uses existing src/main.rs if present
cargo init --lib     # for a library
```

`cargo init` expects sources in `src/`. If your file is `main.rs` at the top level, move it to `src/main.rs`.

## Fix 3: you only want to compile one file

For a quick single-file program you don't need Cargo:

```bash
rustc main.rs
./main
```

This doesn't support dependencies from crates.io; use Cargo for anything that needs them.

## Fix 4: wrong file name

Cargo looks for exactly `Cargo.toml` (capital C). `cargo.toml` won't be found on case-sensitive file systems, and a manifest saved as `Cargo.toml.txt` by a Windows editor won't either. Check with `ls -la`, and turn on file extensions in Windows Explorer.

## Fix 5: editors and rust-analyzer

If VS Code shows a similar complaint from rust-analyzer ("failed to discover workspace"), the folder you opened doesn't contain the `Cargo.toml` at its root. Either open the project folder itself (File > Open Folder), or tell rust-analyzer where the manifests are in `.vscode/settings.json`:

```json
{
  "rust-analyzer.linkedProjects": [
    "backend/Cargo.toml"
  ]
}
```

## Fix 6: CI and Docker

In CI scripts or Dockerfiles, the working directory is often not the crate directory:

```dockerfile
WORKDIR /app
COPY Cargo.toml Cargo.lock ./
COPY src ./src
RUN cargo build --release
```

Make sure `Cargo.toml` is actually copied (check `.dockerignore`) and that `WORKDIR` matches where it lands. In GitHub Actions, use `working-directory:` on the step, or `--manifest-path`.

## Workspaces

In a workspace, running Cargo from any member directory works because Cargo walks up to the root `Cargo.toml`. If you have several unrelated crates in one repo, add a root workspace manifest:

```toml
[workspace]
members = ["backend", "cli"]
resolver = "2"
```
