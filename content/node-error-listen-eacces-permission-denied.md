---
error: "Error: listen EACCES: permission denied 0.0.0.0:80"
error_full: |
  node:events:497
        throw er; // Unhandled 'error' event
        ^

  Error: listen EACCES: permission denied 0.0.0.0:80
      at Server.setupListenHandle [as _listen2] (node:net:1872:21)
      at listenInCluster (node:net:1937:12)
      at Server.listen (node:net:2042:7)
  Emitted 'error' event on Server instance at:
    code: 'EACCES',
    errno: -13,
    syscall: 'listen',
    address: '0.0.0.0',
    port: 80
cat: npm
description: "The OS refused to let your Node.js process bind the port. On Linux and macOS this is a privileged port below 1024 run without root; on Windows it is usually a port reserved by Hyper-V/WinNAT."
tldr: "Run the app on a high port (e.g. `PORT=3000`) and put nginx or another reverse proxy on 80/443. If Node must bind 80 directly on Linux, grant the capability: `sudo setcap 'cap_net_bind_service=+ep' \"$(readlink -f \"$(which node)\")\"`. On Windows check `netsh interface ipv4 show excludedportrange protocol=tcp` and pick a port outside those ranges."
keywords: node listen eacces permission denied 0.0.0.0 80 443 port 3000 privileged port below 1024 setcap cap_net_bind_service windows excluded port range winnat hyper-v express
related: [node-error-listen-eaddrinuse-address-already-in-use, linux-address-already-in-use, npm-eacces-permission-denied]
---
## What it means

`EACCES` on `listen` is not "port already in use" (that is `EADDRINUSE`). It means the kernel denied permission to bind that address and port.

- **Linux / macOS:** ports 0-1023 are privileged. Only root, or a process with `CAP_NET_BIND_SERVICE` on Linux, can bind them. Node apps started as a normal user on port 80 or 443 fail this way. (Recent macOS versions allow unprivileged binding on all interfaces, so on a Mac this is less common.)
- **Windows:** you can get `EACCES` even on ports like 3000, 5000 or 8080. Windows reserves blocks of ports for Hyper-V, WSL2 and Docker Desktop (via the WinNAT service), and binding inside a reserved range is denied.

## Fix 1: use a high port behind a reverse proxy (recommended)

Don't run Node as root. Listen on a port above 1024 and let nginx (or Caddy, a load balancer, etc.) handle 80/443:

```js
const port = process.env.PORT || 3000;
app.listen(port, () => console.log(`listening on ${port}`));
```

```nginx
server {
    listen 80;
    server_name example.com;
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

This also gives you TLS termination and static file serving in one place.

## Fix 2: give the node binary the bind capability (Linux)

```bash
sudo setcap 'cap_net_bind_service=+ep' "$(readlink -f "$(which node)")"
getcap "$(readlink -f "$(which node)")"
```

`readlink -f` matters: `setcap` must be applied to the real binary, not a symlink (nvm, n and distro packages all use symlinks). Note this lets *every* script run with that node binary bind low ports, and you must redo it after upgrading Node.

## Fix 3: systemd capability for a service

If the app runs as a systemd service, grant the capability only to that service:

```ini
[Service]
User=app
ExecStart=/usr/bin/node /srv/app/server.js
AmbientCapabilities=CAP_NET_BIND_SERVICE
```

```bash
sudo systemctl daemon-reload && sudo systemctl restart app
```

## Fix 4: lower the privileged port range (Linux)

On a dedicated machine or container you can let any user bind from port 80 up:

```bash
sudo sysctl -w net.ipv4.ip_unprivileged_port_start=80
echo 'net.ipv4.ip_unprivileged_port_start=80' | sudo tee /etc/sysctl.d/99-ports.conf
```

This affects all users on the host, so prefer Fix 1-3 on shared servers.

## Fix 5: Windows reserved ports

If the port is above 1024 and you still get `EACCES` on Windows, list the excluded ranges in an admin terminal:

```powershell
netsh interface ipv4 show excludedportrange protocol=tcp
```

If your port falls inside one of the ranges, either pick another port, or restart WinNAT so the ranges are re-allocated (admin terminal):

```powershell
net stop winnat
net start winnat
```

Stopping WinNAT briefly breaks networking for WSL2 and Docker Desktop containers.

## Avoid: sudo npm start

Running `sudo node server.js` works, but the whole app (and every dependency) then runs as root, and files it creates become root-owned. If you do it in a container, run as a non-root user and map the port instead: `docker run -p 80:3000 ...`.
