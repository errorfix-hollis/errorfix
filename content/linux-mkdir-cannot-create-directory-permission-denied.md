---
error: "mkdir: cannot create directory: Permission denied"
error_full: |
  mkdir: cannot create directory ‘/opt/myapp’: Permission denied
cat: linux
description: "Your user has no write permission on the parent directory. Find out which directory blocks you with `namei -l`, then create it with sudo and hand it over with chown, or pick a location you own."
tldr: "Check the parent: `ls -ld /opt` or `namei -l /opt/myapp`. For system paths use `sudo mkdir -p /opt/myapp && sudo chown \"$USER\": /opt/myapp`. In your own tree, fix ownership left by earlier sudo commands with `sudo chown -R \"$USER\": <dir>`. In containers, match the UID of the mounted volume."
keywords: linux mkdir cannot create directory permission denied sudo mkdir chown parent directory write permission namei docker volume uid nfs root_squash selinux
related: [linux-permission-denied-running-script, linux-chmod-changing-permissions-operation-not-permitted, linux-read-only-file-system]
---
## What it means

Creating a directory means adding an entry to its **parent** directory, so you need write (`w`) and execute (`x`) permission on the parent, not on the new directory. The error comes from `mkdir`, but the same cause is behind `EACCES` from scripts, `npm`, `pip` and build tools that create folders.

Find the blocking directory:

```bash
ls -ld /opt
namei -l /opt/myapp/data     # shows owner and mode of every path component
id                           # your user and groups
```

Use the [chmod calculator](/tools/chmod-calculator/) if the mode bits are unclear.

## Cause 1: the parent is a system directory

`/opt`, `/usr/local`, `/var`, `/srv` and `/etc` are owned by root. Create the directory with sudo, then give it to the user that will write in it:

```bash
sudo mkdir -p /opt/myapp
sudo chown "$USER": /opt/myapp
```

For a service account use that user instead, e.g. `sudo chown www-data: /var/www/site`.

Don't make the parent world-writable (`chmod 777 /opt`) to work around this.

## Cause 2: ownership was changed by an earlier sudo

Running a build or tool with sudo in your own project leaves root-owned folders behind (`node_modules`, `build`, `.cache`, `target`). Later commands as your user then fail inside them:

```bash
find . -maxdepth 2 ! -user "$USER" | head
sudo chown -R "$USER": .
```

Then stop running that tool with sudo.

## Cause 3: `sudo mkdir` with a redirect or a wrong path

`sudo` applies only to the command, not to a shell redirect or to `cd`. This fails even with sudo:

```bash
sudo echo x > /opt/myapp/file     # redirect runs as you
```

Use `sudo mkdir -p` / `sudo tee` instead:

```bash
echo x | sudo tee /opt/myapp/file
```

Also check for typos: `mkdir /home/data` (a new folder at the top of /home) vs `mkdir ~/data`.

## Cause 4: Docker bind mounts and volumes

In a container, the process often runs as a non-root UID (e.g. 1000 or `node`), while a bind-mounted host directory is owned by another UID. Compare:

```bash
ls -ln /host/path
docker exec <container> id
```

Fix by giving the host directory to the container's UID (`sudo chown -R 1000:1000 /host/path`), by running the container with your UID (`docker run --user "$(id -u):$(id -g)" ...`), or by creating and chowning the directory in the Dockerfile before switching `USER`:

```dockerfile
RUN mkdir -p /app/data && chown -R node:node /app/data
USER node
```

## Cause 5: NFS root_squash

On NFS shares exported with `root_squash` (the default), root on the client is mapped to `nobody`, so even `sudo mkdir` gets Permission denied. Create the directory as a user who has write access on the server, or change the export on the NFS server.

## Cause 6: SELinux or AppArmor

If permissions look fine but a service still can't create directories, check for denials:

```bash
sudo ausearch -m avc -ts recent       # SELinux
sudo dmesg | grep -i apparmor         # AppArmor
```

On SELinux systems, label the directory for the service (e.g. with `semanage fcontext` and `restorecon`) instead of disabling SELinux.

## Different error?

`Read-only file system` and `No space left on device` are separate problems with their own fixes; `File exists` means the path is already there (use `mkdir -p` to ignore that).
