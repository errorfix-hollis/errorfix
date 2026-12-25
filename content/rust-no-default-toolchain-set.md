---
error: "error: rustup could not choose a version of cargo to run, no default is configured"
error_full: |
  error: rustup could not choose a version of cargo to run, because one wasn't specified explicitly, and no default is configured.
  help: run 'rustup default stable' to download the latest stable release of Rust and set it as your default toolchain.
  error: no override and no default toolchain set
cat: rust
description: "rustup is installed but no Rust toolchain is selected, so it does not know which cargo or rustc to run. Set a default toolchain with one command, and fix the cases where sudo, CI or a different user hides your existing setup."
tldr: "Run `rustup default stable` (downloads the stable toolchain if needed and makes it the default). Check with `rustup show`. If it happens only under `sudo` or in CI, that environment uses a different home: run cargo without sudo, or set `RUSTUP_HOME`/`CARGO_HOME` and run `rustup default stable` there."
keywords: rust rustup could not choose a version of cargo to run no default is configured no override and no default toolchain set rustup default stable rustup show toolchain install sudo cargo ci docker rust-toolchain.toml
related: [rust-could-not-find-cargo-toml, rust-linker-cc-not-found, rust-package-cannot-be-built-because-it-requires-rustc-or-newer]
---
## What it means

`cargo`, `rustc` and friends in `~/.cargo/bin` are small rustup proxies. Each time you run one, rustup picks a toolchain from, in order: a `+toolchain` argument (`cargo +nightly build`), the `RUSTUP_TOOLCHAIN` variable, a directory override or `rust-toolchain.toml` file, and finally the **default** toolchain. When none of these is set, you get this error. Older rustup versions print `error: no override and no default toolchain set`.

See what rustup knows:

```bash
rustup show
rustup toolchain list
```

## Fix 1: set a default toolchain

```bash
rustup default stable
```

This installs the latest stable toolchain if it is missing and sets it as the default. Use `rustup default nightly` or a specific version (`rustup default 1.80.0`) if you need one.

Typical ways to end up here: running the installer with `--default-toolchain none`, removing the only toolchain with `rustup toolchain uninstall`, or installing rustup from a distro package (e.g. `apt install rustup`, `brew install rustup`), which does not install a toolchain for you.

## Fix 2: it only fails with sudo

```bash
sudo cargo install something      # fails
```

`sudo` runs as root, with root's `HOME`, so rustup looks in `/root/.rustup`, where nothing is installed (or finds a different rustup). Avoid sudo with cargo: `cargo install` puts binaries in `~/.cargo/bin`, which needs no root. If a build step really needs root, build first as your user and copy the result with sudo.

## Fix 3: CI, Docker or another user

Each user and each container has its own rustup home. In a Dockerfile, the official `rust` images already set a default. If you install rustup yourself:

```dockerfile
RUN curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
ENV PATH="/root/.cargo/bin:${PATH}"
```

If you share an install via environment variables, every process must see the same values:

```bash
export RUSTUP_HOME=/opt/rust/rustup
export CARGO_HOME=/opt/rust/cargo
rustup default stable
```

## Fix 4: pin the toolchain per project

Instead of relying on a global default, commit a `rust-toolchain.toml` to the project root:

```toml
[toolchain]
channel = "stable"
components = ["clippy", "rustfmt"]
```

rustup then uses that channel inside the project. Depending on the rustup version and settings, a missing toolchain named there is installed automatically on first use, or you need `rustup toolchain install` once.

## Check which cargo you run

If `rustup show` looks fine but the error remains, another rustup or cargo may be first on `PATH`:

```bash
which -a cargo rustup
```

Remove the duplicate (for example a distro `rustup` package next to the curl installer) or fix `PATH` so `~/.cargo/bin` comes first.
