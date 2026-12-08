---
error: "E: Unable to correct problems, you have held broken packages."
error_full: |
  Some packages could not be installed. This may mean that you have
  requested an impossible situation or if you are using the unstable
  distribution that some required packages have not yet been created
  or been moved out of Incoming.
  The following information may help to resolve the situation:

  The following packages have unmet dependencies:
   foo : Depends: libbar (>= 2.0) but 1.8-1 is to be installed
  E: Unable to correct problems, you have held broken packages.
cat: linux
description: "apt cannot find a set of package versions that satisfies all dependencies. Despite the wording, it rarely means you put a hold on packages; it is usually mixed repositories, a PPA or .deb built for another release, or an incomplete upgrade."
tldr: "Read the `unmet dependencies` lines above the error. Run `sudo apt update && sudo apt --fix-broken install && sudo apt full-upgrade`, check `apt-mark showhold`, and use `apt-cache policy <dependency>` to see which repository is offering the conflicting version. Remove PPAs/repos meant for another Ubuntu/Debian release."
keywords: e unable to correct problems you have held broken packages unmet dependencies depends but is to be installed apt-get install ubuntu debian ppa apt-mark showhold apt-cache policy aptitude fix-broken
related: [linux-dpkg-returned-an-error-code-1, linux-package-has-no-installation-candidate, linux-e-unable-to-locate-package]
---
## What it means

apt computed what it would need to install and found a conflict it can't resolve on its own. "Held broken packages" is apt's generic phrasing; the useful part is the **unmet dependencies** list just above it, for example:

```
 foo : Depends: libbar (>= 2.0) but 1.8-1 is to be installed
```

This says `foo` needs `libbar` 2.0 or newer, but the best version apt can get is 1.8-1. Your job is to find out why.

## Fix 1: refresh and finish any half-done work

```bash
sudo apt update
sudo apt --fix-broken install
sudo apt full-upgrade
```

An interrupted upgrade or stale package lists leaves the system with mismatched versions. After this, retry the install.

## Fix 2: check for actual holds

```bash
apt-mark showhold
```

If a package in the dependency chain is listed, release it (if you don't need it pinned):

```bash
sudo apt-mark unhold libbar
```

Also look for pins in `/etc/apt/preferences` and `/etc/apt/preferences.d/`.

## Fix 3: find which repository the versions come from

```bash
apt-cache policy libbar
apt-cache policy foo
```

This lists every available version and its source. Typical findings:

- **A PPA or third-party repo for a different release.** E.g. a `focal` repo on Ubuntu 22.04 (`jammy`), or a Debian repo added to Ubuntu. List them:

  ```bash
  grep -r "^deb\|^Types\|^Suites" /etc/apt/sources.list /etc/apt/sources.list.d/
  ```

  Remove or fix the line, then `sudo apt update`.
- **A package from a newer repo already installed**, pulling dependencies the main repo can't provide. Downgrade it to the distro version: `sudo apt install libbar=1.8-1`.
- **Missing repository components.** Some dependencies live in `universe` on Ubuntu: `sudo add-apt-repository universe`.

## Fix 4: install the dependency explicitly to see the real conflict

apt only shows the first level. Ask for the dependency directly to go one level deeper:

```bash
sudo apt install libbar
```

Repeat down the chain until you reach the package that conflicts or comes from the wrong place.

## Fix 5: let aptitude propose a solution

`aptitude` has a more flexible resolver and offers alternatives (including downgrades):

```bash
sudo apt install aptitude
sudo aptitude install foo
```

Read the proposal carefully: the first one is often "don't install foo". Press `n` to see the next solution. Don't accept one that removes many packages you need.

## Fix 6: a `.deb` built for another release

Downloaded `.deb` files (e.g. from a vendor website) may require library versions your release doesn't have. Install with apt so dependencies are resolved:

```bash
sudo apt install ./package.deb
```

If it still fails, get the build for your exact release (`lsb_release -a`), use the vendor's apt repository, or use a Snap/Flatpak/AppImage version instead.

## Avoid

Don't force things with `dpkg --force-depends` or by deleting files under `/var/lib/dpkg`: it leaves apt in a broken state that blocks every future install.
