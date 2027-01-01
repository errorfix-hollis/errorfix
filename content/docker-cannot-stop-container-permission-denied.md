---
error: "Error response from daemon: cannot stop container: permission denied"
error_full: |
  Error response from daemon: cannot stop container: 4f2a9c1e7b3d: permission denied
  Error response from daemon: cannot kill container: 4f2a9c1e7b3d: permission denied
  Error response from daemon: Cannot restart container mycontainer: permission denied
cat: docker
description: "The Docker daemon tried to send a signal to the container's process and the kernel refused. On Ubuntu this is almost always AppArmor: a profile mismatch (often after an AppArmor or Docker update, or with the snap version of Docker) blocks the signal."
tldr: "Check the kernel log: `sudo dmesg | grep -i apparmor | tail`. If you see `apparmor=\"DENIED\" operation=\"signal\"`, run `sudo aa-remove-unknown` and retry `docker stop`. If that doesn't help, restart the daemon (`sudo systemctl restart docker`) or reboot. Snap Docker users often fix it for good by switching to Docker's apt packages."
keywords: docker cannot stop container permission denied cannot kill container permission denied apparmor aa-remove-unknown docker snap ubuntu dmesg apparmor denied signal docker rm -f
related: [docker-permission-denied-docker-sock, docker-container-name-already-in-use, docker-oci-runtime-exec-failed]
---
## What it means

`docker stop` asks the daemon to send `SIGTERM` (then `SIGKILL`) to the container's main process. The message comes from the daemon, not from your client, so it is **not** the same as the `docker.sock` permission problem — adding yourself to the `docker` group or using `sudo` won't change it. Something at the kernel level is blocking the signal, and on Ubuntu/Debian that's usually an AppArmor rule.

Confirm it:

```bash
sudo dmesg | grep -i apparmor | tail
# or
sudo journalctl -k | grep -i 'apparmor="DENIED"' | tail
```

A line with `operation="signal"` and `profile="docker-default"` (or a snap profile name) confirms the cause.

## Fix 1: remove stale AppArmor profiles

This commonly happens when AppArmor's loaded profiles no longer match what's on disk, for example after a package upgrade. `aa-remove-unknown` unloads profiles that aren't backed by a file in `/etc/apparmor.d`:

```bash
sudo aa-remove-unknown
docker stop mycontainer
```

`aa-remove-unknown` is part of the `apparmor` package on Ubuntu (`sudo apt install apparmor` if the command is missing); add `-n` for a dry run that only lists what it would remove. It unloads *all* unknown profiles, including any you loaded manually from elsewhere; containers keep running, and Docker loads its default profile again, if it is missing, when it next starts a container.

## Fix 2: restart Docker or reboot

```bash
sudo systemctl restart docker
```

Restarting the daemon stops containers unless live-restore is enabled. If the container still can't be stopped, a reboot clears the mismatched state.

## Fix 3: Docker installed as a snap

The snap package runs Docker under strict confinement with its own AppArmor profiles. Check whether you have it:

```bash
snap list docker
```

If it's installed, consider switching to the packages from Docker's official apt repository (see Docker's "Install Docker Engine on Ubuntu" docs). Removing the snap deletes the images, containers and volumes stored inside it, so export anything you need **before** this step. Then remove it before installing the apt packages, so two daemons don't fight over the socket:

```bash
sudo snap remove docker
```

## Fix 4: the container runs with a custom profile

If you started the container with `--security-opt apparmor=myprofile`, that profile may not allow receiving signals from the daemon. Fix the profile, or test without it. As a diagnostic only:

```bash
docker run --security-opt apparmor=unconfined ...
```

Don't leave production containers unconfined.

## Still stuck: kill the process directly

As a one-off you can stop the process from the host:

```bash
docker inspect --format '{{.State.Pid}}' mycontainer
sudo kill -9 <PID>
```

If even that is denied, the issue is kernel-side and a reboot is the reliable way out.
