---
error: "Pseudo-terminal will not be allocated because stdin is not a terminal."
error_full: |
  Pseudo-terminal will not be allocated because stdin is not a terminal.
cat: ssh
description: "ssh wanted a terminal (because of `-t`, or for an interactive login shell) but its own input is a pipe, file or heredoc, not a keyboard. It's a warning: ssh continues without a TTY."
tldr: "If you feed commands through a heredoc or pipe, you don't need a TTY: use `ssh -T host <<'EOF' ... EOF` to silence it, or pass the command as an argument (`ssh host 'cmd1 && cmd2'`). If the remote program really needs a terminal (sudo prompt, top, interactive shell), force one with `ssh -tt`."
keywords: ssh pseudo-terminal will not be allocated because stdin is not a terminal heredoc -t -tt -T tty script jenkins ci sudo remote command requesttty
related: [docker-the-input-device-is-not-a-tty, linux-sudo-a-terminal-is-required-to-read-the-password, ssh-connection-closed-by-remote-host]
---
## What it means

A pseudo-terminal (PTY) is what makes the remote side behave like an interactive terminal: line editing, colors, password prompts, Ctrl+C. When ssh's **stdin** is not a terminal (a heredoc, a pipe, `< file`, or a CI job with no TTY) and ssh would otherwise request a PTY, it prints this message and runs without one.

Typical trigger:

```bash
ssh user@server <<EOF
cd /app
git pull
EOF
```

With no command argument, ssh starts a login shell, which normally gets a PTY. Because stdin is the heredoc, it can't, so you see the warning. The commands still run.

## Fix 1: don't request a TTY (heredocs, scripts)

If the remote commands are non-interactive, tell ssh explicitly that you don't want a PTY:

```bash
ssh -T user@server <<'EOF'
cd /app
git pull
./restart.sh
EOF
```

Quoting the delimiter (`<<'EOF'`) stops your *local* shell from expanding `$VARS` and `$(...)` inside the block, which is usually what you want for remote commands.

Another clean option is to run a remote shell that reads a local script:

```bash
ssh user@server 'bash -s' < deploy.sh
```

## Fix 2: pass the command as an argument

With a command argument, ssh doesn't allocate a PTY by default, so there's no warning:

```bash
ssh user@server 'cd /app && git pull && ./restart.sh'
```

## Fix 3: force a TTY when the remote side needs one

Some programs won't work without a terminal: `sudo` asking for a password, `top`, `vim`, interactive installers. A single `-t` isn't enough when ssh's stdin isn't a terminal; use `-tt` to force it:

```bash
ssh -tt user@server 'sudo systemctl restart nginx'
```

With a forced PTY, a script that waits for input will hang in CI. For automation, prefer allowing passwordless sudo for the specific command over forcing a terminal.

## Fix 4: `RequestTTY` in ssh config

If a host entry in `~/.ssh/config` contains `RequestTTY yes` or `RequestTTY force`, connections ask for a TTY. For scripts, override it:

```bash
ssh -o RequestTTY=no user@server 'cmd'
```

## Related messages

- `sudo: a terminal is required to read the password` is the remote side complaining because no PTY was allocated. See [that page](/linux/linux-sudo-a-terminal-is-required-to-read-the-password/).
- `the input device is not a TTY` is Docker's version of the same situation; see [the input device is not a TTY](/docker/docker-the-input-device-is-not-a-tty/).
