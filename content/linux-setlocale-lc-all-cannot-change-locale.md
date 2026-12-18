---
error: "bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)"
error_full: |
  -bash: warning: setlocale: LC_ALL: cannot change locale (en_US.UTF-8)
  perl: warning: Setting locale failed.
  perl: warning: Please check that your locale settings:
  	LANGUAGE = (unset),
  	LC_ALL = "en_US.UTF-8",
  	LANG = "en_US.UTF-8"
      are supported and installed on your system.
  perl: warning: Falling back to the standard locale ("C").
cat: linux
description: "A locale is set in your environment (LANG / LC_ALL / LC_CTYPE), but that locale isn't generated on this system. Common on fresh servers and minimal Docker images, and when SSH forwards your local machine's locale to a server."
tldr: "Generate the locale: Ubuntu `sudo locale-gen en_US.UTF-8 && sudo update-locale LANG=en_US.UTF-8`; Debian uncomment `en_US.UTF-8 UTF-8` in `/etc/locale.gen` and run `sudo locale-gen` (or `sudo dpkg-reconfigure locales`). Install the `locales` package if missing. In Docker use `ENV LANG=C.UTF-8`. If SSH forwards an odd value like `LC_CTYPE=UTF-8` from macOS, stop the client sending it."
keywords: linux bash warning setlocale lc_all cannot change locale en_us.utf-8 perl warning setting locale failed locale-gen update-locale dpkg-reconfigure locales lc_ctype ssh sendenv acceptenv docker c.utf-8
related: [linux-sudo-unable-to-resolve-host, linux-e-unable-to-locate-package, python-unicodeencodeerror-charmap-codec-cant-encode-character]
---
## What it means

Programs ask the C library to switch to the locale named in `LC_ALL`, `LC_*` or `LANG`. If the locale data for that name isn't installed, the call fails: bash prints the `setlocale` warning and Perl (and anything using it, such as `apt` scripts) prints `Setting locale failed`. Things still run in the `C` locale, but you may get broken UTF-8 output and the warnings on every command.

See what's set and what exists:

```bash
locale          # current settings (errors here confirm the problem)
locale -a       # locales actually installed
```

If `en_US.utf8` is missing from `locale -a`, generate it.

## Fix 1: generate the locale (Ubuntu)

```bash
sudo apt install locales      # minimal/cloud images may not have it
sudo locale-gen en_US.UTF-8
sudo update-locale LANG=en_US.UTF-8
```

Log out and back in (or open a new SSH session).

## Fix 2: generate the locale (Debian)

Debian's `locale-gen` reads `/etc/locale.gen`:

```bash
sudo apt install locales
sudo sed -i 's/^# *en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen
sudo locale-gen
sudo update-locale LANG=en_US.UTF-8
```

Or interactively: `sudo dpkg-reconfigure locales`.

On Fedora/RHEL, install a language pack instead: `sudo dnf install glibc-langpack-en`.

## Fix 3: SSH is forwarding your local locale

Many SSH clients send `LANG` and `LC_*` (`SendEnv LANG LC_*` in the client's `ssh_config`), and Debian/Ubuntu servers accept them (`AcceptEnv LANG LC_*` in `sshd_config`). If your laptop uses a locale the server doesn't have, e.g. `de_DE.UTF-8`, every login warns.

macOS Terminal often sets `LC_CTYPE=UTF-8`, which is not a valid locale name on Linux, giving `cannot change locale (UTF-8)`. Options:

- Generate the forwarded locale on the server (Fix 1/2).
- Stop sending it: comment out `SendEnv LANG LC_*` in the client's `/etc/ssh/ssh_config`, or in macOS Terminal uncheck *Settings > Profiles > Advanced > Set locale environment variables on startup*.
- Override it on the server in `~/.bashrc`: `export LC_ALL=C.UTF-8` (only if `locale -a` lists `C.utf8`).

## Fix 4: an invalid LC_ALL set by hand

`LC_ALL` overrides everything, so a bad value there breaks all categories. Check where it comes from:

```bash
grep -rn "LC_ALL" ~/.bashrc ~/.profile /etc/environment /etc/default/locale 2>/dev/null
```

Usually you don't need `LC_ALL` at all; set `LANG` and remove the `LC_ALL` line.

## Fix 5: Docker images

Minimal images (debian-slim, ubuntu) ship only `C`, `C.UTF-8` and `POSIX`. The simplest fix is to use the built-in UTF-8 locale:

```dockerfile
ENV LANG=C.UTF-8
```

If you really need `en_US.UTF-8`:

```dockerfile
RUN apt-get update && apt-get install -y locales \
 && sed -i 's/^# *en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
 && locale-gen \
 && rm -rf /var/lib/apt/lists/*
ENV LANG=en_US.UTF-8
```
