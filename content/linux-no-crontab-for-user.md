---
error: "no crontab for user"
error_full: |
  $ crontab -l
  no crontab for alice
  $ crontab -e
  no crontab for alice - using an empty one
cat: linux
description: "\"no crontab for user\" just means that user has no personal crontab yet; it is not a failure. Here is how to create one, where root and system cron jobs live, and how to add jobs from a script."
tldr: "Create the crontab with `crontab -e` (pick an editor, add a line such as `*/5 * * * * /home/alice/job.sh`, save). `sudo crontab -l` shows root's crontab, not yours. System jobs in `/etc/crontab` and `/etc/cron.d/` never appear in `crontab -l`. To add a job from a script: `(crontab -l 2>/dev/null; echo \"0 3 * * * /path/backup.sh\") | crontab -`."
keywords: no crontab for user crontab -l crontab -e using an empty one root sudo crontab /etc/cron.d /etc/crontab cron job add script
related: [linux-permission-denied-running-script, linux-command-not-found, linux-sudo-a-terminal-is-required-to-read-the-password]
---
## What it means

Each user can have one personal crontab, stored by cron in a spool directory (`/var/spool/cron/crontabs/<user>` on Debian/Ubuntu, `/var/spool/cron/<user>` on RHEL/Fedora). `crontab -l` prints it. If the file doesn't exist yet, it prints `no crontab for <user>` and exits with status 1.

So the message is informational. It matters only when you expected jobs to be there.

## Cause 1: you never created one

### Fix 1

```bash
crontab -e
```

The first run on Ubuntu asks you to choose an editor (`select-editor` changes it later, or run `EDITOR=nano crontab -e`). `no crontab for alice - using an empty one` is normal here. Add a job and save:

```
# m h dom mon dow command
*/5 * * * * /home/alice/bin/job.sh >> /home/alice/job.log 2>&1
```

Check it was installed with `crontab -l`. Not sure about the schedule fields? Paste the line into the [cron expression explainer](/tools/cron-expression-explainer/).

## Cause 2: you are looking at the wrong user

`sudo crontab -l` lists **root's** crontab. Jobs you added with plain `crontab -e` belong to your own user, and vice versa.

### Fix 2

```bash
crontab -l                 # your user
sudo crontab -l            # root
sudo crontab -l -u www-data   # another user
```

## Cause 3: the jobs are system cron files

These are not per-user crontabs and are never shown by `crontab -l`:

- `/etc/crontab`
- `/etc/cron.d/*`
- `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, `/etc/cron.monthly/`

Look there directly:

```bash
cat /etc/crontab
ls -l /etc/cron.d/
```

Lines in `/etc/crontab` and `/etc/cron.d/` have an extra user field: `0 3 * * * root /usr/local/bin/backup.sh`.

On many modern systems, scheduled tasks are systemd timers instead: `systemctl list-timers`.

## Cause 4: scripts that fail because of the exit code

Scripts that run `crontab -l | ...` under `set -e` or `pipefail` can stop, because `crontab -l` exits non-zero when there is no crontab.

### Fix 4

Ignore the error and merge in the new line:

```bash
(crontab -l 2>/dev/null; echo "0 3 * * * /usr/local/bin/backup.sh") | crontab -
```

To avoid duplicates when the script runs again:

```bash
job="0 3 * * * /usr/local/bin/backup.sh"
(crontab -l 2>/dev/null | grep -vF "$job"; echo "$job") | crontab -
```

## Related: not allowed to use crontab

`You (alice) are not allowed to use this program (crontab)` is different: access is restricted by `/etc/cron.allow` or `/etc/cron.deny`. If `cron.allow` exists, only users listed in it can use `crontab`; add the user there (as root).

## Job still doesn't run?

Make sure the cron service is running (`systemctl status cron` on Debian/Ubuntu, `systemctl status crond` on RHEL), use absolute paths (cron has a minimal `PATH`), and make the script executable with `chmod +x`.
