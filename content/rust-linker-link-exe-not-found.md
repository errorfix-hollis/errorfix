---
error: "error: linker `link.exe` not found"
error_full: |
  error: linker `link.exe` not found
    |
    = note: program not found

  note: the msvc targets depend on the msvc linker but `link.exe` was not found

  note: please ensure that Visual Studio 2017 or later, or Build Tools for Visual Studio were installed with the Visual C++ option.
cat: rust
description: "On Windows, Rust's default `x86_64-pc-windows-msvc` toolchain uses Microsoft's linker, `link.exe`, which comes with Visual Studio's C++ build tools. They are not installed (or the C++ workload was not selected)."
tldr: "Install Build Tools for Visual Studio with the **Desktop development with C++** workload (includes MSVC and a Windows SDK), then open a new terminal and run `cargo build` again. Alternative without Visual Studio: use the GNU toolchain, `rustup toolchain install stable-x86_64-pc-windows-gnu` and `rustup default stable-x86_64-pc-windows-gnu`."
keywords: rust error linker link.exe not found windows msvc visual studio build tools desktop development with c++ windows sdk rustup x86_64-pc-windows-msvc gnu toolchain cargo build
related: [rust-linker-cc-not-found, rust-linking-with-cc-failed, rust-failed-to-run-custom-build-command-for-openssl-sys]
---
## What it means

`rustc` compiles your code to object files, then calls a platform linker to produce the `.exe`. On Windows, rustup installs the MSVC target by default, which links with `link.exe` from Microsoft's C++ toolchain. Rust doesn't ship that linker. If Visual Studio's C++ tools are missing, the very first `cargo build` or `cargo run` fails with this error, even for "Hello, world".

Check which toolchain you use:

```powershell
rustup show
```

A default host like `x86_64-pc-windows-msvc` needs the MSVC build tools.

## Fix 1: install the Visual Studio C++ build tools (recommended)

1. Download **Build Tools for Visual Studio** (or Visual Studio Community) from Microsoft's Visual Studio downloads page.
2. In the installer, tick the **Desktop development with C++** workload. Keep the selected **MSVC ... C++ x64/x86 build tools** and a **Windows 11 SDK** (or Windows 10 SDK) component.
3. Finish the install, then **close and reopen** your terminal and editor.

```powershell
cargo build
```

`rustup-init.exe` offers to install the prerequisites when it finds no Visual Studio. It installs Visual Studio **Community**, which isn't free for every company, so check the license terms first.

With winget you can install the build tools from the command line:

```powershell
winget install Microsoft.VisualStudio.2022.BuildTools --override "--wait --passive --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"
```

## Cause 2: Visual Studio installed without C++

Visual Studio installed only for C# / .NET, or VS Code (which is unrelated), doesn't include `link.exe`. Open **Visual Studio Installer**, click **Modify** on your installation, and add **Desktop development with C++**.

## Cause 3: SDK missing

If linking gets further but fails with `cannot open input file 'kernel32.lib'` or similar, the MSVC tools are there but the Windows SDK isn't. Add a Windows SDK component in the Visual Studio Installer.

## Fix 4: use the GNU toolchain instead

If you can't install Visual Studio, switch to the `windows-gnu` target, which links with MinGW-w64:

```powershell
rustup toolchain install stable-x86_64-pc-windows-gnu
rustup default stable-x86_64-pc-windows-gnu
cargo build
```

Or only for one project: `rustup override set stable-x86_64-pc-windows-gnu` in its folder. Crates that bind to C/C++ libraries may need a full MinGW installation (for example via MSYS2) to compile their native parts. The MSVC toolchain remains the better-supported choice on Windows.

## Cause 5: a different `link` program is picked up

Git for Windows, MSYS2 and Cygwin ship a GNU `link` utility (it creates hard links, it is not a linker). If cargo ends up running that one, the error changes to `linking with link.exe failed` with GNU usage output such as `extra operand`. Run cargo from a normal PowerShell or cmd window (or the "Developer PowerShell for VS") rather than a shell that puts MSYS/Cygwin `/usr/bin` first on PATH.

## Cross-compiling from Linux or macOS

If you see this while targeting `x86_64-pc-windows-msvc` from a non-Windows machine, there's no MSVC linker available. Target `x86_64-pc-windows-gnu` with `mingw-w64` installed, or use a tool such as `cargo-xwin` built for MSVC cross-compilation.
