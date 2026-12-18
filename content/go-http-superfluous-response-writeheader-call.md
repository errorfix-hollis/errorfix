---
error: "http: superfluous response.WriteHeader call"
error_full: |
  2026/12/18 10:42:07 http: superfluous response.WriteHeader call from main.handler (main.go:31)
cat: go
description: "Your handler set the HTTP status after the response headers were already sent. The first `Write()` (or an earlier `WriteHeader`) commits a status, so the later `WriteHeader` call is ignored and Go logs this warning."
tldr: "Order every response as: set headers with `w.Header().Set(...)`, then call `w.WriteHeader(code)` once, then write the body. Add `return` after `http.Error(...)`. Encode JSON into a buffer first if encoding can fail. The log names the function and line of the extra call."
keywords: go golang http superfluous response.writeheader call net/http handler writeheader write json encoder http.error middleware status code already written
related: [go-invalid-memory-address-or-nil-pointer-dereference, node-err-http-headers-sent-cannot-set-headers-after-they-are-sent]
---
## What it means

In `net/http` the status line and headers go out once. They are sent when you call `w.WriteHeader(code)`, or implicitly with status 200 on the first `w.Write(...)`. Any later `WriteHeader` call can't change anything, so the server logs `superfluous response.WriteHeader call` and the client gets the first status.

It's a warning, not a crash, but it usually means clients get a wrong status (often a `200` with an error message in the body). The log tells you where the ignored call happened, e.g. `from main.handler (main.go:31)`.

It's the Go equivalent of Node's [Cannot set headers after they are sent](/javascript/node-err-http-headers-sent-cannot-set-headers-after-they-are-sent/).

## Cause 1: writing the body before the status

```go
func handler(w http.ResponseWriter, r *http.Request) {
    json.NewEncoder(w).Encode(resp)   // sends 200 + body
    w.WriteHeader(http.StatusCreated) // superfluous
}
```

Status first, body after:

```go
func handler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(resp)
}
```

Headers set with `w.Header().Set` after `WriteHeader` or `Write` are also silently ignored, so set them first too.

## Cause 2: missing return after an error response

```go
if err != nil {
    http.Error(w, "bad request", http.StatusBadRequest)
    // no return: execution continues
}
w.WriteHeader(http.StatusOK)          // superfluous
```

`http.Error` writes headers and body; it doesn't stop your function. Add `return`:

```go
if err != nil {
    http.Error(w, "bad request", http.StatusBadRequest)
    return
}
```

## Cause 3: encoding failed halfway

```go
if err := json.NewEncoder(w).Encode(data); err != nil {
    http.Error(w, err.Error(), 500)   // too late, 200 already sent
}
```

If encoding can fail, encode into a buffer first:

```go
var buf bytes.Buffer
if err := json.NewEncoder(&buf).Encode(data); err != nil {
    http.Error(w, "internal error", http.StatusInternalServerError)
    return
}
w.Header().Set("Content-Type", "application/json")
w.WriteHeader(http.StatusOK)
w.Write(buf.Bytes())
```

## Cause 4: a helper and its caller both write

A `writeJSON(w, code, v)` helper writes the status, then the handler (or a defer) writes another one. Or a recovery middleware calls `WriteHeader(500)` after the handler already wrote part of the body. Make sure exactly one place owns the response for each code path.

## Cause 5: a middleware wrapper

Logging or metrics middleware often wraps `http.ResponseWriter` to capture the status code. If the wrapper calls the underlying `WriteHeader` from both its own `WriteHeader` and `Write` methods without tracking whether it already did, every response triggers the warning, and the log points into the middleware. Track a `wroteHeader` flag:

```go
type statusRecorder struct {
    http.ResponseWriter
    status      int
    wroteHeader bool
}

func (r *statusRecorder) WriteHeader(code int) {
    if r.wroteHeader {
        return
    }
    r.status = code
    r.wroteHeader = true
    r.ResponseWriter.WriteHeader(code)
}

func (r *statusRecorder) Write(b []byte) (int, error) {
    if !r.wroteHeader {
        r.WriteHeader(http.StatusOK)
    }
    return r.ResponseWriter.Write(b)
}
```

Frameworks such as Gin print their own variant (`[WARNING] Headers were already written`) for the same mistake: setting a status after `c.JSON(...)` or calling two response methods in one handler.
