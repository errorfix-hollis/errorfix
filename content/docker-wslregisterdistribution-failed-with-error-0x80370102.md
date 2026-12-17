---
error: "WslRegisterDistribution failed with error: 0x80370102"
error_full: |
  Installing, this may take a few minutes...
  WslRegisterDistribution failed with error: 0x80370102
  Please enable the Virtual Machine Platform Windows feature and ensure virtualization is enabled in the BIOS.
  For information please visit https://aka.ms/enablevirtualization
  Press any key to continue...
cat: docker
description: "WSL 2 can't start its lightweight VM because hardware virtualization isn't available to Windows: it's disabled in the BIOS/UEFI, the Virtual Machine Platform feature is off, or the hypervisor is disabled at boot. Docker Desktop's WSL 2 backend fails for the same reason."
tldr: "Enable virtualization (Intel VT-x / AMD SVM) in BIOS/UEFI, then in an admin PowerShell run `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart` and `bcdedit /set hypervisorlaunchtype auto`, and reboot. Check Task Manager → Performance → CPU shows 'Virtualization: Enabled'. Inside a VM, enable nested virtualization on the host."
keywords: wslregisterdistribution failed with error 0x80370102 wsl 2 virtual machine platform enable virtualization bios vt-x amd svm hypervisorlaunchtype bcdedit dism docker desktop ubuntu windows 10 11 nested virtualization
related: [docker-wsl-2-installation-is-incomplete, docker-error-during-connect-pipe-docker-engine, docker-cannot-connect-to-the-docker-daemon]
---
## What it means

WSL 2 runs Linux in a small Hyper-V based virtual machine. Error `0x80370102` means Windows couldn't start that VM because the required virtualization support isn't working. You'll see it when first launching Ubuntu (or another distro) after `wsl --install`, and Docker Desktop with the WSL 2 backend fails for the same reason.

Check the current state first. In **Task Manager → Performance → CPU**, look for **Virtualization: Enabled**. Or in PowerShell:

```powershell
systeminfo | findstr /i "Virtualization Hyper-V"
```

If it says a hypervisor has been detected, the firmware side is fine and the problem is in Windows.

## Fix 1: enable virtualization in BIOS/UEFI

If Task Manager shows **Virtualization: Disabled**, reboot into the firmware setup (often `F2`, `F10`, `Del` or `Esc` at power-on; on Windows 11 also *Settings → System → Recovery → Advanced startup → UEFI Firmware Settings*). The option is usually called:

- Intel: **Intel Virtualization Technology**, **VT-x** or **Intel VT**
- AMD: **SVM Mode** or **AMD-V**

Enable it, save and reboot.

## Fix 2: turn on Virtual Machine Platform (and WSL)

Run PowerShell **as Administrator**:

```powershell
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

Reboot, then:

```powershell
wsl --update
wsl --install -d Ubuntu
```

You can also tick **Virtual Machine Platform** and **Windows Subsystem for Linux** in *Turn Windows features on or off* (`optionalfeatures.exe`).

## Fix 3: the hypervisor is disabled at boot

Some tools (older VirtualBox/VMware setups, Android emulators, troubleshooting guides) set the boot hypervisor to off. Check and restore it from an admin prompt:

```powershell
bcdedit /enum | findstr -i hypervisorlaunchtype
bcdedit /set hypervisorlaunchtype auto
```

Reboot afterwards.

## Fix 4: Windows is itself a virtual machine

If you run Windows inside Hyper-V, VMware, VirtualBox or a cloud VM, WSL 2 needs **nested virtualization** enabled on the host.

Hyper-V host (VM must be powered off):

```powershell
Set-VMProcessor -VMName "Win11-Dev" -ExposeVirtualizationExtensions $true
```

VMware Workstation: VM settings → Processors → enable *Virtualize Intel VT-x/EPT or AMD-V/RVI*. On cloud providers, choose an instance type that supports nested virtualization.

## Fix 5: Memory Integrity / security software

Rarely, third-party antivirus or virtualization-based security conflicts keep the VM from starting. If everything above is enabled and the error persists, check for pending Windows updates and try temporarily disabling third-party security software to test.

## Workaround: use WSL 1

If you can't enable virtualization (locked-down company laptop, old CPU), WSL 1 doesn't need it:

```powershell
wsl --set-default-version 1
wsl --install -d Ubuntu
# or convert an existing distro
wsl --set-version Ubuntu 1
```

WSL 1 is fine for many command-line tasks, but **Docker Desktop requires WSL 2 or Hyper-V**, so for Docker you have to get virtualization working.
