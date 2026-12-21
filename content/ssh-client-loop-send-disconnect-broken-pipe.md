---
error: "client_loop: send disconnect: Broken pipe"
error_full: |
  client_loop: send disconnect: Broken pipe
  Connection to 203.0.113.10 closed.
cat: ssh
description: "An established SSH session was dropped because the TCP connection died, usually after a period of inactivity when a NAT router, firewall or load balancer silently forgot the idle connection."
tldr: "Send keepalives from the client: add `ServerAliveInterval 60` and `ServerAliveCountMax 3` under `Host *` in `~/.ssh/config` (or run `ssh -o ServerAliveInterval=60 host`). On the server you can set `ClientAliveInterval 60` in `/etc/ssh/sshd_config`. Use `tmux` or `screen` so long jobs survive a disconnect."
keywords: ssh client_loop send disconnect broken pipe connection closed idle timeout serveraliveinterval clientaliveinterval keepalive nat firewall tmux
related: [ssh-connection-closed-by-remote-host, ssh-connection-timed-out, ssh-kex-exchange-identification-connection-closed]
---
## What it means

The session was working, then the SSH client tried to write to the socket and found the other end gone (`EPIPE`, "Broken pipe"). The server did not close it cleanly: the path between you and the server dropped it. The most common reason is idle timeout. Home routers, corporate firewalls, cloud NAT gateways and load balancers track TCP connections and discard ones that have been quiet for a few minutes. The next keystroke then fails.

Other causes: Wi-Fi/VPN reconnecting, laptop sleep, the server rebooting, or the server's own idle-timeout settings.

## Fix 1: client-side keepalives (most effective)

Make the client send a small encrypted keepalive every 60 seconds so the connection is never idle. Edit `~/.ssh/config`:

```
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

`ServerAliveCountMax 3` means the client gives up after 3 unanswered keepalives (about 3 minutes) instead of hanging. For a one-off:

```bash
ssh -o ServerAliveInterval=60 user@host
```

Make sure the file is only writable by you (`chmod 600 ~/.ssh/config`), otherwise SSH refuses it.

## Fix 2: server-side keepalives

If you manage the server, have sshd probe clients. In `/etc/ssh/sshd_config`:

```
ClientAliveInterval 60
ClientAliveCountMax 3
```

Then reload:

```bash
sudo sshd -t && sudo systemctl reload ssh    # the unit is "sshd" on RHEL/Fedora/Arch
```

Also check that no shell timeout is logging you out: `echo $TMOUT` (a non-empty value auto-closes idle shells).

## Fix 3: keep work running after a disconnect

Keepalives can't save you from a sleeping laptop or a dropped VPN. Run long jobs inside a terminal multiplexer on the server:

```bash
tmux new -s work      # start
# ...connection drops...
ssh user@host
tmux attach -t work   # reattach, job still running
```

`screen -S work` / `screen -r work` works the same way. For a single command, `nohup cmd > out.log 2>&1 &` also survives the hangup.

## Cause 4: network or MTU problems

If the session dies within seconds even while active (for example when running a command that prints a lot), the problem is not idleness. Check for packet loss with `mtr host`, try a wired connection, or disconnect the VPN. Over some VPNs, a too-large MTU causes big packets to vanish; lowering the interface MTU (e.g. `sudo ip link set dev wg0 mtu 1380`) can help.

## Cause 5: the server closed it

Look at the server log for the time of the drop:

```bash
sudo journalctl -u ssh --since "1 hour ago"   # or -u sshd
```

Messages about `Timeout, client not responding` mean ClientAlive settings fired; OOM or reboot messages in `journalctl -k` point at the server itself.
