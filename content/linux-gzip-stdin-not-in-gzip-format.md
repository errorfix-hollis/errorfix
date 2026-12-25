---
error: "gzip: stdin: not in gzip format"
error_full: |
  gzip: stdin: not in gzip format
  tar: Child returned status 1
  tar: Error is not recoverable: exiting now
cat: linux
description: "tar -z or gunzip was given a file that is not gzip-compressed: often a plain tar, an xz/bzip2/zip archive, or an HTML error page saved by a failed download. Check the real type with file and extract it the right way."
tldr: "Run `file archive.tar.gz` to see what it really is. Plain tar: `tar -xf archive.tar.gz` (no `z`). xz: `tar -xJf`. bzip2: `tar -xjf`. Zip: `unzip`. If `file` says HTML or ASCII text, the download failed: re-download with `curl -fL -o file URL` or `wget`."
keywords: linux gzip stdin not in gzip format tar child returned status 1 error is not recoverable exiting now tar xzf tar.gz xz bzip2 zip html download curl -L file command
related: [linux-cp-cannot-stat-no-such-file-or-directory, linux-cannot-execute-binary-file, linux-no-space-left-on-device]
---
## What it means

`tar -xzf` pipes the file through `gzip -d`. gzip checks the first two bytes for its magic number (`1f 8b`) and, when they are missing, prints `not in gzip format`. tar then reports that its child process failed. The file name ending in `.gz` or `.tgz` means nothing: the content is something else.

Find out what it really is:

```bash
file archive.tar.gz
head -c 300 archive.tar.gz     # look at the start of the file
ls -l archive.tar.gz           # suspiciously small?
```

## Cause 1: it is an uncompressed tar

`file` says `POSIX tar archive`. Some servers or browsers decompress the file on download but keep the `.gz` name. Drop the `z`:

```bash
tar -xf archive.tar.gz
```

GNU tar and macOS (bsdtar) detect the compression automatically when extracting with plain `tar -xf`, so that form works for most archives.

## Cause 2: a different compression format

| `file` output | Extract with |
|---------------|--------------|
| `XZ compressed data` | `tar -xJf file.tar.xz` |
| `bzip2 compressed data` | `tar -xjf file.tar.bz2` |
| `Zstandard compressed data` | `tar --zstd -xf file.tar.zst` (GNU tar) |
| `Zip archive data` | `unzip file.zip` |
| `7-zip archive data` | `7z x file.7z` |

## Cause 3: the download saved an HTML page

`file` says `HTML document` or `ASCII text`, and the file is a few KB. You saved a redirect, login, 404 or "rate limited" page instead of the archive. Look at it:

```bash
head -c 500 archive.tar.gz
```

Common reasons:

- `curl` without `-L` saved the redirect response (GitHub release and archive links redirect). Use:

  ```bash
  curl -fL -o archive.tar.gz "https://example.com/archive.tar.gz"
  ```

  `-f` makes curl fail on HTTP errors instead of saving the error page.
- The URL points to a web page (a "download" page, a Google Drive or SourceForge landing page) rather than the file itself.
- The URL needs authentication (private repo, expired token).

## Cause 4: incomplete or corrupted download

If `file` says gzip but extraction stops with `unexpected end of file`, the transfer was cut. Test the archive and compare checksums:

```bash
gzip -t archive.tar.gz
sha256sum archive.tar.gz          # Linux
shasum -a 256 archive.tar.gz      # macOS
```

Re-download if the checksum does not match the one published. Resume an interrupted download with `curl -C - -fLO URL` or `wget -c URL`.

## Cause 5: the file was transferred as text

FTP in ASCII mode or a tool that converts line endings corrupts binary files. Transfer again in binary mode (`scp`, `rsync`, `sftp` are always binary).

## Cause 6: piping from another command

In `curl -s URL | tar -xz`, any error page is piped straight into tar and you get the same message. Add `-fL` to curl so it fails loudly, or download to a file first and check it with `file`.
