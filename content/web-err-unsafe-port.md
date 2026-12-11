---
error: "ERR_UNSAFE_PORT"
error_full: |
  This site can't be reached
  The webpage at http://localhost:6000/ might be temporarily down or it may have moved permanently to a new web address.
  ERR_UNSAFE_PORT
cat: web
description: "Chrome (and other Chromium browsers) refuse to connect to a set of ports reserved for non-HTTP services such as X11, SIP, IRC and mail. Your server is probably fine; the browser blocks the port before sending a request."
tldr: "Move your dev server to a normal port such as 3000, 5173, 8000 or 8080. If you must use the port, start Chrome with `--explicitly-allowed-ports=6000` (comma-separated list). In Firefox the equivalent is the `network.security.ports.banned.override` pref in about:config."
keywords: chrome err_unsafe_port this site cant be reached port 6000 6665 6666 6667 6668 6669 5060 10080 blocked port restricted port explicitly-allowed-ports firefox this address is restricted network.security.ports.banned.override localhost dev server
related: [web-err-connection-refused, web-err-address-unreachable, node-error-listen-eaddrinuse-address-already-in-use]
---
## What it means

Browsers keep a list of "restricted" ports and will not make HTTP requests to them, as a protection against cross-protocol attacks (a web page tricking your browser into sending data to an SMTP, IRC or X11 server). When you open a URL with such a port, Chrome stops immediately with `ERR_UNSAFE_PORT`. No request ever leaves the browser, so you won't see anything in your server logs.

Firefox shows the same block as **"This address is restricted"**.

You can confirm the server itself works with curl, which has no such list:

```bash
curl -i http://localhost:6000/
```

## Ports that commonly trigger it

The full list is long and includes most well-known non-HTTP ports. Ones developers hit in practice:

| Port | Reserved for |
|---|---|
| 6000 | X11 |
| 6665-6669, 6697 | IRC |
| 5060, 5061 | SIP |
| 2049 | NFS |
| 10080 | Amanda backup (added to Chrome's list in 2021) |
| 21, 22, 25, 110, 143, 465, 587, 993, 995 | FTP, SSH, mail |

Ports 80, 443 and common dev ports (3000, 4200, 5000, 5173, 8000, 8080, 8443, 9000) are allowed.

## Fix 1: change the port (recommended)

Pick a normal port for your app or dev server. Examples:

```bash
PORT=3000 npm start                  # many Node apps / Create React App
npx vite --port 5173
python -m http.server 8000
flask run --port 5001
```

For a Docker container, remap the host side only: `docker run -p 8080:6000 myimage`, then browse to `http://localhost:8080`.

This also fixes the problem for everyone else who runs the project, which a browser flag won't.

## Fix 2: allow the port in Chrome / Edge

Start the browser with a command-line flag (close all its windows first, or it will reuse the running process):

```bash
# Linux
google-chrome --explicitly-allowed-ports=6000,6666
# macOS
open -a "Google Chrome" --args --explicitly-allowed-ports=6000
```

On Windows, add the flag to the shortcut's *Target* field after `chrome.exe"`.

## Fix 3: allow the port in Firefox

1. Open `about:config`.
2. Create a **String** preference `network.security.ports.banned.override`.
3. Set it to the port(s), e.g. `6000` or `6000,6666`.

## Fix 4: fetch() / XHR from your own page

If the error appears for a `fetch()` to an API on a restricted port, the same rule applies to page requests: the request fails with a network error (`TypeError: Failed to fetch` in the console). Move the API to an allowed port or put it behind a reverse proxy on 80/443.
