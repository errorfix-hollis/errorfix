---
error: "Received message too long (sftp / scp)"
error_full: |
  Received message too long 1349281121
  Ensure the remote shell produces no output for non-interactive sessions.
  Connection closed
cat: ssh
description: "SFTP (and scp, which uses SFTP by default in OpenSSH 9+) broke because the remote shell prints text on login, such as an echo in .bashrc. Make the startup files silent for non-interactive sessions and transfers work again."
tldr: "Something in the remote user's shell startup files (`~/.bashrc`, `~/.bash_profile`, `~/.zshrc`, `/etc/bash.bashrc`) prints output. Test with `ssh user@host true | wc -c` (must print 0). Wrap the output in an interactive check, e.g. put `[[ $- != *i* ]] && return` near the top of `~/.bashrc`, or move echo/banner lines to `~/.bash_profile` guarded the same way."
keywords: ssh sftp received message too long 1349281121 ensure the remote shell produces no output for non-interactive sessions scp bashrc echo filezilla winscp rsync connection closed
related: [ssh-subsystem-request-failed-on-channel-0, ssh-connection-closed-by-remote-host, ssh-pseudo-terminal-will-not-be-allocated-because-stdin-is-not-a-terminal]
---
## What it means

SFTP is a binary protocol that runs over the SSH channel. The first 4 bytes the client receives are supposed to be the length of the first packet. If the remote shell prints text first, the client reads those characters as a length and gets an absurd number.

The number tells you what was printed: it is the first four bytes of the text as an integer. Decode it:

```bash
printf '%08x' 1349281121 | xxd -r -p; echo     # -> Plea  ("Please ...")
```

Values like `1416128883` decode to `This`, and so on. Recent OpenSSH clients add the hint `Ensure the remote shell produces no output for non-interactive sessions`.

Since OpenSSH 9.0, `scp` also uses the SFTP protocol by default, so scp fails the same way. FileZilla and WinSCP show related errors such as "Received unexpected end-of-file from SFTP server".

## Confirm the cause

A non-interactive command must produce no output:

```bash
ssh user@host true | wc -c        # anything other than 0 is the problem
ssh user@host true | head          # shows what is printed
```

## Fix 1: guard `~/.bashrc`

Bash reads `~/.bashrc` for non-interactive SSH commands too. Add this as the first line of the remote `~/.bashrc`:

```bash
[[ $- != *i* ]] && return
```

or the POSIX form:

```bash
case $- in *i*) ;; *) return ;; esac
```

Move any `echo`, `fortune`, `neofetch`, `cat motd`, `nvm` messages or similar below that line.

## Fix 2: guard other startup files

Check every file the remote shell may read:

```bash
grep -nE 'echo|printf|cat |fortune|neofetch' ~/.bashrc ~/.bash_profile ~/.profile ~/.zshrc ~/.zshenv /etc/bash.bashrc /etc/profile 2>/dev/null
```

For zsh, `~/.zshenv` is read by every zsh, including non-interactive ones, so never print from it. Wrap output in:

```bash
if [[ -o interactive ]]; then echo "Welcome"; fi    # zsh
if [ -t 1 ]; then echo "Welcome"; fi                # any shell: only if stdout is a terminal
```

## Fix 3: a command in the startup file writes to stdout

Tools started in `.bashrc` (conda init, `ssh-agent` without redirection, a `cd` into a missing directory) can print messages. Redirect them:

```bash
eval "$(ssh-agent -s)" > /dev/null
```

## Workaround: legacy scp

Until the startup files are fixed, `scp -O` uses the old SCP protocol, which tolerates some output (it can still fail). `rsync` is affected by the same problem, so fix the shell output rather than relying on workarounds.

## Server side: SFTP subsystem

If the account has no shell output at all and still fails, check the server's `/etc/ssh/sshd_config`. `Subsystem sftp internal-sftp` does not start the user's shell, so startup files cannot interfere:

```
Subsystem sftp internal-sftp
```

Restart sshd after changing it (`sudo systemctl restart ssh` or `sshd` depending on the distro), keeping your current session open in case of mistakes.
