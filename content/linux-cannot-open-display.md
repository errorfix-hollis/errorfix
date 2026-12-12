---
error: "Error: Can't open display"
error_full: |
  Error: Can't open display:
  cannot open display: :0
  _tkinter.TclError: no display name and no $DISPLAY environment variable
cat: linux
description: "A graphical program could not find or connect to an X server. DISPLAY is unset (SSH session, cron, sudo, container), or the X server refuses the connection."
tldr: "Over SSH, connect with `ssh -X user@host` (needs `X11Forwarding yes` on the server and `xauth` installed). For headless servers and scripts, don't open a window: run under `xvfb-run yourcommand`, or for matplotlib set `MPLBACKEND=Agg`. In Docker, pass `-e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix` and allow access with `xhost +local:`."
keywords: linux cannot open display can't open display :0 DISPLAY environment variable ssh -X X11 forwarding xauth xhost xvfb-run docker gui wayland sudo tkinter matplotlib no display name
related: [linux-command-not-found, linux-failed-to-connect-to-bus, python-modulenotfounderror-no-module-named-tkinter]
---
## What it means

X11 programs (xclock, gedit, Firefox, Tk, Qt and GTK apps under Xwayland) connect to a display server named by the `DISPLAY` environment variable, such as `:0` (local) or `localhost:10.0` (SSH-forwarded). If `DISPLAY` is empty or the server rejects the client, you get `Can't open display`.

Check first:

```bash
echo "$DISPLAY"          # empty = no display configured
echo "$XDG_SESSION_TYPE" # x11 or wayland on a desktop
```

## Cause 1: SSH session without X11 forwarding

Fix 1: connect with forwarding:

```bash
ssh -X user@server      # -Y for trusted forwarding if -X gives errors
echo $DISPLAY            # should show something like localhost:10.0
xclock                   # test
```

On the server, `/etc/ssh/sshd_config` needs `X11Forwarding yes`, and the `xauth` package must be installed (`sudo apt install xauth`). Restart sshd after changing the config. On macOS install XQuartz; on Windows use an X server such as VcXsrv, or MobaXterm.

## Cause 2: headless server, CI or cron job

There is no screen at all. Don't try to set `DISPLAY=:0` on a server without a desktop.

Fix 2: run with a virtual framebuffer:

```bash
sudo apt install xvfb
xvfb-run -a your-gui-command
```

Or avoid the GUI. For matplotlib, use a non-interactive backend and save the figure:

```python
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt
plt.plot([1, 2, 3]); plt.savefig("plot.png")
```

Browsers have headless modes (`--headless`), as do Selenium and Playwright.

## Cause 3: cron or a systemd service on a desktop machine

Cron and services don't inherit your session's environment. If the job must show something on your logged-in desktop:

```bash
DISPLAY=:0 XAUTHORITY=/home/me/.Xauthority notify-send "Backup done"
```

The `XAUTHORITY` path differs between setups (on some desktops it lives under `/run/user/<uid>/`); check `echo $XAUTHORITY` in your desktop terminal.

## Cause 4: sudo or su dropped the variables

`sudo gedit` may lose `DISPLAY`/`XAUTHORITY`, and on Wayland, root apps are not allowed to connect by default. Prefer not running GUI apps as root: use `sudoedit file` or the app's own privilege prompt. If you must:

```bash
xhost +SI:localuser:root
sudo -E gedit /etc/hosts
xhost -SI:localuser:root      # revoke afterwards
```

## Cause 5: GUI inside a Docker container

```bash
xhost +local:
docker run --rm -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  myimage xclock
```

`xhost +local:` lets any local process connect to your display; revoke it with `xhost -local:` when done.

## Cause 6: WSL

On Windows 11 with WSLg, `DISPLAY` is set automatically; update with `wsl --update` if it isn't. On older setups run an X server on Windows and point `DISPLAY` at it.
