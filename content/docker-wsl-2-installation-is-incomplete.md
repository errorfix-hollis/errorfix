---
error: "WSL 2 installation is incomplete."
error_full: |
  WSL 2 installation is incomplete.
  The WSL 2 Linux kernel is now installed using a separate MSI update package. Please click the link and follow the instructions to install the kernel update: https://aka.ms/wsl2kernel.
  Press Restart after installing the Linux kernel.
cat: docker
description: "Docker Desktop on Windows uses the WSL 2 backend, and it found WSL 2 missing or only partly set up: usually the WSL kernel is not installed or outdated, or the Windows features WSL 2 needs are not enabled."
tldr: "In an admin PowerShell run `wsl --update`, then `wsl --set-default-version 2`, then restart Windows and Docker Desktop. If `wsl` is missing, run `wsl --install`. Make sure virtualization is enabled in BIOS/UEFI (Task Manager > Performance > CPU shows 'Virtualization: Enabled')."
keywords: docker desktop wsl 2 installation is incomplete wsl2 kernel update aka.ms wsl2kernel wsl --update windows virtual machine platform hyper-v virtualization bios windows 10 11
related: [docker-error-during-connect-pipe-docker-engine, docker-cannot-connect-to-the-docker-daemon]
---
## What it means

WSL 2 runs a real Linux kernel in a lightweight VM. Docker Desktop's default backend needs three things on Windows:

1. The **Windows Subsystem for Linux** feature.
2. The **Virtual Machine Platform** feature.
3. The **WSL 2 Linux kernel** (installed and updated separately from Windows).

The message appears when one of them is missing, most often the kernel. Check what you have in PowerShell:

```powershell
wsl --status
wsl --version
```

If `wsl --version` is not recognized, you have the old in-Windows WSL; updating fixes that too.

## Fix 1: install or update the WSL kernel

Open **PowerShell as Administrator**:

```powershell
wsl --update
wsl --set-default-version 2
wsl --shutdown
```

Then restart Docker Desktop (or click **Restart** in its dialog). On machines without Microsoft Store access, `wsl --update --web-download` downloads from GitHub instead of the Store.

The manual alternative is the kernel MSI linked from the message (`https://aka.ms/wsl2kernel`), but `wsl --update` is simpler on current Windows 10/11.

## Fix 2: enable the required Windows features

If WSL itself isn't installed, the easiest route is:

```powershell
wsl --install
```

This enables the features and installs a default distribution. To enable just the features:

```powershell
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

**Restart Windows** after enabling features; Docker won't see them until then.

You can also do this in *Turn Windows features on or off*: tick *Virtual Machine Platform* and *Windows Subsystem for Linux*.

## Fix 3: virtualization is disabled in firmware

WSL 2 needs hardware virtualization (Intel VT-x / AMD-V, often called "SVM Mode" on AMD boards). Check *Task Manager > Performance > CPU*: it must show **Virtualization: Enabled**. If it says Disabled, reboot into BIOS/UEFI setup and enable it.

Inside a VM (e.g. Windows running in VMware or Hyper-V), nested virtualization must be enabled on the host for WSL 2 to work.

## Fix 4: your Windows build is too old

WSL 2 requires a reasonably recent Windows 10 or Windows 11 build. Run `winver`; if you are on an old build, install pending Windows Updates, then repeat Fix 1.

## Fix 5: switch Docker to the Hyper-V backend (Pro/Enterprise only)

On Windows Pro, Enterprise or Education you can avoid WSL 2: Docker Desktop *Settings > General*, untick **Use the WSL 2 based engine**, and make sure the Hyper-V feature is enabled. Windows Home has no Hyper-V, so WSL 2 is the only option there.

## After it starts

Verify from PowerShell:

```powershell
wsl -l -v
docker run --rm hello-world
```

`wsl -l -v` should list `docker-desktop` with VERSION 2.
