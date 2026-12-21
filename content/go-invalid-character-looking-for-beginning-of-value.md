---
error: "invalid character '<' looking for beginning of value"
error_full: |
  invalid character '<' looking for beginning of value
cat: go
description: "Go's `encoding/json` was asked to decode data that is not JSON. The character in quotes is the first byte it choked on: `<` usually means an HTML error page, other characters mean plain text, a BOM, or malformed JSON."
tldr: "Read the body and print it before decoding: `body, _ := io.ReadAll(resp.Body); log.Printf(\"%d %s\", resp.StatusCode, body)`. Check the status code and `Content-Type` first, fix the URL/auth so the server returns JSON, and only then `json.Unmarshal(body, &v)`. Strip a UTF-8 BOM with `bytes.TrimPrefix(body, []byte(\"\\xef\\xbb\\xbf\"))`."
keywords: go golang invalid character looking for beginning of value json unmarshal decoder html response status code content-type bom utf-8 encoding/json syntaxerror invalid character after top-level value
related: [go-invalid-memory-address-or-nil-pointer-dereference, js-unexpected-token-in-json, python-jsondecodeerror-expecting-value]
---
## What it means

`json.Unmarshal` or `json.NewDecoder(r).Decode` returns a `*json.SyntaxError` with this text when the first non-whitespace byte can't start a JSON value. Valid JSON begins with `{`, `[`, `"`, a digit, `-`, `t`, `f` or `n`. The quoted character tells you what you actually got:

| Character | Likely content |
|---|---|
| `'<'` | HTML or XML: an error page, login page, proxy page |
| `'p'`, `'N'`, `'I'` ... | plain text such as `page not found`, `Not Found`, `Internal Server Error` |
| `'ï'` | a UTF-8 byte order mark (`EF BB BF`) at the start |
| `'\''` | single-quoted pseudo-JSON (`{'a': 1}`) |
| `'\x1f'` | gzip-compressed bytes you didn't decompress |

## Step 1: look at what you're decoding

Don't decode straight from `resp.Body` while debugging. Read it, log it, then decode:

```go
resp, err := http.Get(url)
if err != nil {
    return err
}
defer resp.Body.Close()

body, err := io.ReadAll(resp.Body)
if err != nil {
    return err
}
if resp.StatusCode != http.StatusOK {
    return fmt.Errorf("unexpected status %d: %.200s", resp.StatusCode, body)
}

var out Result
if err := json.Unmarshal(body, &out); err != nil {
    return fmt.Errorf("decode: %w; body starts: %.200s", err, body)
}
```

Paste the body into the [JSON formatter](/tools/json-formatter/) to see exactly where it breaks.

## Cause 1: the server returned an HTML error page

A 404, 401, 502 or a CDN/WAF challenge page comes back as HTML. Typical reasons: wrong path or base URL, missing `/api` prefix, missing or expired token, or hitting the frontend dev server instead of the API. Fix the request; checking `StatusCode` as above turns this into a clear error.

Some APIs only return JSON when you ask for it:

```go
req, _ := http.NewRequest(http.MethodGet, url, nil)
req.Header.Set("Accept", "application/json")
req.Header.Set("Authorization", "Bearer "+token)
resp, err := http.DefaultClient.Do(req)
```

## Cause 2: a BOM or stray bytes in a file

Files saved by some Windows editors start with a BOM, which shows up as `invalid character 'ï'`. Strip it:

```go
data = bytes.TrimPrefix(data, []byte("\xef\xbb\xbf"))
```

## Cause 3: the value isn't JSON at all

YAML, TOML, `.env` files, query strings or Go struct dumps (`{Name:x}`) will all fail. Use the right parser (for YAML, `gopkg.in/yaml.v3`). Configuration with comments or trailing commas is also not valid JSON for `encoding/json`.

## Cause 4: decoding the wrong thing

Common slips:

```go
json.Unmarshal([]byte(resp.Status), &v)   // the status line, not the body
json.Unmarshal([]byte(filename), &v)      // the path, not the file contents
```

Read the file first: `data, err := os.ReadFile(filename)`.

## Cause 5: manually set Accept-Encoding

Go's `http.Client` transparently decompresses gzip only if *it* added the `Accept-Encoding` header. If you set `Accept-Encoding: gzip` yourself, you get raw gzip bytes and must wrap the body in `gzip.NewReader`. Usually the fix is to not set that header.

## Related: "invalid character ... after top-level value"

That variant means the start was valid JSON but extra data followed, for example two JSON objects concatenated or newline-delimited JSON. Use a `json.Decoder` and call `Decode` in a loop for streams of values.
