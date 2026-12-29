---
error: "tar: Error is not recoverable: exiting now"
error_full: |
  tar (child): archive.tar.gz: Cannot open: No such file or directory
  tar (child): Error is not recoverable: exiting now
  tar: Child returned status 2
  tar: Error is not recoverable: exiting now

  gzip: stdin: not in gzip format
  tar: Child returned status 1
  tar: Error is not recoverable: exiting now
cat: linux
description: "tar gave up, and the real reason is in the lines above this one: usually a wrong path, a file that isn't really a tar archive, or an incomplete download. Check the file with ls and file, then extract with tar -xf."
tldr: "Read the first line of the output, not the last. `Cannot open` means a wrong path or missing permission. `not in gzip format` means the file isn't gzip: run `file archive.tar.gz`, then use `tar -xf` so tar detects the format. `Unexpected EOF` means the download is incomplete, so download it again."
keywords: tar error is not recoverable exiting now child returned status 1 2 cannot open no such file or directory not in gzip format unexpected eof in archive this does not look like a tar archive xz cannot exec
related: [linux-gzip-stdin-not-in-gzip-format, linux-cp-cannot-stat-no-such-file-or-directory, linux-no-space-left-on-device]
---
## What it means

This is only tar's closing line. The cause is printed **above** it. `Child returned status` means the helper program tar started (gzip, xz, bzip2) failed. Find your first line here:

| First line | Go to |
|---|---|
| `Cannot open: No such file or directory` | Cause 1 |
| `not in gzip format`, `is not a bzip2 file` | Cause 2 |
| `This does not look like a tar archive` | Cause 2 |
| `unexpected end of file`, `Unexpected EOF in archive` | Cause 3 |
| `xz: Cannot exec` | Cause 4 |
| `Cannot open: Permission denied` | Cause 5 |

## Cause 1: the path is wrong

```bash
ls -l archive.tar.gz
pwd
```

Check the spelling, the extension (`.tgz` or `.tar.gz`) and the folder you're in. Quote names that contain spaces.

The file name must come right after `f`. In `tar -xfz archive.tar.gz`, tar takes `z` as the file name. Write `tar -xzf archive.tar.gz`.

## Cause 2: the file isn't what its name says

```bash
file archive.tar.gz
```

- `gzip compressed data`: fine, extract with `tar -xzf`
- `XZ compressed data` or `bzip2 compressed data`: wrong extension, or wrong flag
- `POSIX tar archive`: it isn't compressed, so leave out `z`
- `HTML document` or `ASCII text`: you downloaded an error page

For the middle two, let tar detect the compression itself:

```bash
tar -xf archive.tar.gz
```

Detection needs a real file. When piping, GNU tar can't do it and prints `Archive is compressed. Use -z option`, so pass the flag: `cat a.tar.gz | tar -xz`.

If it's a web page, look at it with `head archive.tar.gz`, fix the URL and download again so that HTTP errors aren't saved as a file:

```bash
curl -fL -o archive.tar.gz https://example.com/archive.tar.gz
```

`-f` makes curl fail on a 404 and `-L` follows redirects.

## Cause 3: the archive is incomplete

`Unexpected EOF` means the file ends too early, often because of an interrupted download or a full disk. Test it without extracting:

```bash
gzip -t archive.tar.gz && echo OK
```

Compare the size or checksum with the one on the download page, check free space with `df -h .`, and download it again. Files extracted before the error may be there, but the last one is probably cut off, so don't rely on them.

## Cause 4: the decompressor is missing

Minimal servers and containers may not have xz or bzip2:

```
tar (child): xz: Cannot exec: No such file or directory
```

On Debian and Ubuntu:

```bash
sudo apt-get install xz-utils bzip2
```

## Cause 5: no permission to write the archive

When creating an archive, `Cannot open: Permission denied` refers to the output file. Write it somewhere you own:

```bash
tar -czf ~/backup.tar.gz myfolder
```

## On macOS

macOS ships bsdtar instead of GNU tar, so the wording differs. With bsdtar 3.7.2, a missing file gives `Error opening archive: Failed to open 'archive.tar.gz'` and an incomplete one gives `truncated gzip input`. The checks with `ls`, `file` and `gzip -t` are the same. bsdtar also detects the compression when extracting, so a wrong flag such as `z` on an xz file isn't a problem there.
