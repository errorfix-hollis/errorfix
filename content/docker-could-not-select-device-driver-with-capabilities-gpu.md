---
error: "could not select device driver \"\" with capabilities: [[gpu]]"
error_full: |
  docker: Error response from daemon: could not select device driver "" with capabilities: [[gpu]].
  Error response from daemon: could not select device driver "nvidia" with capabilities: [[gpu]]
cat: docker
description: "You asked Docker for a GPU (`--gpus all` or a Compose GPU reservation) but the Docker daemon has no NVIDIA runtime configured. The NVIDIA Container Toolkit is missing or Docker was not restarted after installing it."
tldr: "Install the NVIDIA driver on the host (check with `nvidia-smi`), install `nvidia-container-toolkit`, run `sudo nvidia-ctk runtime configure --runtime=docker`, then `sudo systemctl restart docker`. Test with `docker run --rm --gpus all ubuntu nvidia-smi`."
keywords: docker could not select device driver with capabilities gpu --gpus all nvidia container toolkit nvidia-ctk nvidia-docker2 cuda compose deploy resources devices wsl2
related: [python-assertionerror-torch-not-compiled-with-cuda-enabled, python-cuda-out-of-memory, docker-cannot-connect-to-the-docker-daemon]
---
## What it means

`--gpus` makes Docker look for a device driver that can provide the `gpu` capability. That driver comes from the **NVIDIA Container Toolkit**. If it isn't installed, or the daemon was not restarted after installing it, no driver matches and Docker prints this error (the `""` means no specific driver was requested).

Check the host first:

```bash
nvidia-smi                     # host driver works?
dpkg -l | grep nvidia-container-toolkit
docker info | grep -i runtimes # should list nvidia after setup
```

If `nvidia-smi` fails on the host, install the NVIDIA GPU driver first; the container toolkit uses the host driver.

## Fix 1: install the NVIDIA Container Toolkit (Ubuntu/Debian)

Add NVIDIA's repository and install the toolkit:

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
  | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
  | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt-get update
sudo apt-get install -y nvidia-container-toolkit
```

For RHEL/Fedora and other distros, follow NVIDIA's installation guide for the toolkit; the next steps are the same.

## Fix 2: configure Docker and restart it

Installing the package is not enough; Docker must be told about the runtime:

```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

This writes the `nvidia` runtime into `/etc/docker/daemon.json`. Then test:

```bash
docker run --rm --gpus all ubuntu nvidia-smi
```

The old `nvidia-docker2` package and `nvidia-docker` wrapper are deprecated; the toolkit replaces them.

## Fix 3: Docker Compose GPU syntax

In Compose, request the GPU under `deploy.resources.reservations.devices`:

```yaml
services:
  app:
    image: pytorch/pytorch
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

This still needs the toolkit from Fix 1-2. You can convert a `docker run --gpus` command with the [docker run to Compose converter](/tools/docker-run-to-compose/).

## Cause: Docker Desktop on Linux, or a Snap install

- **Docker Desktop for Linux** runs the engine inside a VM, which does not see your GPU. Use Docker Engine (docker-ce from Docker's apt repo) for GPU containers on Linux.
- **Docker installed via Snap** uses its own daemon configuration, so `nvidia-ctk` edits the wrong file. The simplest fix is to remove the snap and install Docker Engine from Docker's repository.

Check which daemon you are talking to with `docker context ls` and `snap list docker`.

## Cause: Windows / WSL2

With Docker Desktop on Windows, GPU support works through the WSL2 backend. Install the NVIDIA Windows driver (it provides GPU support inside WSL2; do not install a Linux NVIDIA driver inside the WSL distro), use the WSL2 engine in Docker Desktop settings, and update Docker Desktop and WSL (`wsl --update`).

## Cause: rootless Docker

Rootless Docker reads its own config file. Configure that one:

```bash
nvidia-ctk runtime configure --runtime=docker --config=$HOME/.config/docker/daemon.json
systemctl --user restart docker
```
