---
error: "npm ERR! code EJSONPARSE"
error_full: |
  npm ERR! code EJSONPARSE
  npm ERR! path /home/me/app/package.json
  npm ERR! JSON.parse Unexpected token "}" (0x7D) in JSON at position 412 while parsing near "...\"^5.3.0\",\n  },\n  \"devDepend..."
  npm ERR! JSON.parse Failed to parse JSON data.
  npm ERR! JSON.parse Note: package.json must be actual JSON, not just JavaScript.
cat: npm
description: "npm couldn't parse a JSON file it needs, usually package.json (sometimes package-lock.json). It must be strict JSON: no trailing commas, no comments, double quotes only, and no leftover git merge-conflict markers."
tldr: "Open the file at the `path` npm prints and fix the syntax near the reported position: remove trailing commas and comments, use double quotes, remove `<<<<<<<`/`=======`/`>>>>>>>` lines. Validate with `node -e \"JSON.parse(require('fs').readFileSync('package.json','utf8'))\"`. For a broken package-lock.json, fix package.json first, then delete the lockfile and run `npm install`."
keywords: npm err code ejsonparse json.parse failed to parse json data package.json must be actual json not just javascript unexpected token trailing comma merge conflict package-lock.json npm error
related: [npm-enoent-package-json, js-unexpected-token-in-json, npm-ci-can-only-install-packages-when-package-json-and-package-lock-json-are-in-sync]
---
## What it means

`package.json` is parsed with `JSON.parse`, which accepts only strict JSON. The `path` line tells you which file failed, and the `JSON.parse` line gives the character position and a snippet of the text around it. (Newer npm versions print `npm error` instead of `npm ERR!`; the fix is the same.)

Get a precise error with line context:

```bash
node -e "JSON.parse(require('fs').readFileSync('package.json','utf8'))"
```

Or paste the file into the [JSON formatter](/tools/json-formatter/), which highlights where parsing stops.

## Cause 1: trailing comma

The most common cause, especially after deleting the last dependency:

```json
"dependencies": {
  "express": "^4.19.2",
  "dotenv": "^16.4.5",
}
```

Remove the comma after the last entry in every object and array.

## Cause 2: comments or JavaScript syntax

JSON has no comments, single quotes, or unquoted keys:

```json
{
  // build scripts         <- not allowed
  'name': 'app',          <- single quotes not allowed
  scripts: {}             <- key must be quoted
}
```

Use `"name": "app"` and `"scripts": {}`. To document things, use a field like `"//": "note"`, which npm ignores.

## Cause 3: git merge-conflict markers

After a merge or rebase, `package.json` or `package-lock.json` can contain:

```
<<<<<<< HEAD
    "react": "^18.2.0",
=======
    "react": "^18.3.1",
>>>>>>> feature
```

Find them:

```bash
grep -n '^<<<<<<<\|^=======\|^>>>>>>>' package.json package-lock.json
```

Resolve `package.json` by hand (keep the version you want, remove the marker lines). For the lockfile, don't hand-edit; regenerate it from the fixed `package.json`:

```bash
rm package-lock.json
npm install
git add package.json package-lock.json
```

Deleting the lockfile can move other dependencies to newer versions within their ranges, so review the diff and run your tests.

## Cause 4: an empty or truncated file

An editor crash, a failed script that wrote the file, or a disk that filled up can leave a 0-byte or cut-off `package.json` (`Unexpected end of JSON input`). Restore it from git:

```bash
git checkout -- package.json
```

## Cause 5: the error is in a dependency's package.json

If `path` points inside `node_modules`, the installed copy is corrupt (interrupted install). Reinstall:

```bash
rm -rf node_modules
npm install
```

If it persists, run `npm cache verify` and try again.

## Cause 6: wrong encoding

Files saved as UTF-16 (some Windows tools, PowerShell 5 redirection like `echo {} > package.json`) aren't valid UTF-8 JSON. Re-save the file as UTF-8 in your editor. You can check the encoding with `file package.json`.
