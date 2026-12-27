---
error: "panic: send on closed channel"
error_full: |
  panic: send on closed channel

  goroutine 7 [running]:
  main.worker(0xc000012345, 0x3)
  	/home/me/app/main.go:14 +0x45
  created by main.main in goroutine 1
  	/home/me/app/main.go:25 +0x8d
cat: go
description: "A goroutine sent a value on a channel after it had been closed. In Go only the sender side should close a channel, and only once all senders are done. Here's the pattern with sync.WaitGroup that fixes it, plus the related close of closed channel panic."
tldr: "Close a channel only from the sending side, after every sender has finished. With several senders, use a `sync.WaitGroup` and one closer goroutine: `go func() { wg.Wait(); close(ch) }()`. Never close a channel from the receiver to stop senders; signal them with a separate `done` channel or `context.Context` instead. `panic: close of closed channel` means `close` ran twice: guard it with `sync.Once`."
keywords: go golang panic send on closed channel close of closed channel waitgroup sync.Once context cancel goroutine producer consumer close channel receiver race
related: [go-all-goroutines-are-asleep-deadlock, go-fatal-error-concurrent-map-writes, go-invalid-memory-address-or-nil-pointer-dereference]
---
## What it means

Sending on a closed channel always panics in Go. There's no way to check "is it closed?" before sending that is safe under concurrency, so the program has to be structured so that no send can happen after `close`. The stack trace shows the goroutine and line of the send.

Rules that prevent it:

1. Only a sender closes a channel, never a receiver.
2. Close it once, after *all* senders are done.
3. A channel doesn't need closing at all unless a receiver needs to know there's no more data (e.g. to end a `for range` loop).

Run your tests with `go test -race` too: these bugs often come with data races.

## Cause 1: closing while other senders are still running

```go
ch := make(chan int)
for i := 0; i < 3; i++ {
    go func(n int) { ch <- n * n }(i)
}
close(ch)             // senders may not have sent yet -> panic
for v := range ch { fmt.Println(v) }
```

Fix: track senders with a `WaitGroup`, and close from one extra goroutine once they've all returned:

```go
ch := make(chan int)
var wg sync.WaitGroup
for i := 0; i < 3; i++ {
    wg.Add(1)
    go func(n int) {
        defer wg.Done()
        ch <- n * n
    }(i)
}
go func() {
    wg.Wait()
    close(ch)
}()
for v := range ch {
    fmt.Println(v)
}
```

Call `wg.Add` before starting the goroutine, not inside it.

## Cause 2: the receiver closes to stop the producers

```go
for v := range results {
    if v == target {
        close(results)   // workers still sending -> panic
        break
    }
}
```

Use a separate signal the workers listen to, and let them return. A `context.Context` is the idiomatic way:

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

worker := func(ctx context.Context, out chan<- int) {
    for i := 0; ; i++ {
        select {
        case out <- i:
        case <-ctx.Done():
            return
        }
    }
}
```

When the consumer is done it calls `cancel()`. Each send sits in a `select` with `ctx.Done()`, so blocked senders return instead of sending. The channel is then closed (if at all) by whoever owns the senders, after they've returned, as in Cause 1.

## Cause 3: `panic: close of closed channel`

The sibling error: two code paths (two workers, a defer plus an explicit call, a retry) both call `close`. Restructure so one owner closes, or make the close idempotent:

```go
type Stream struct {
    ch        chan Event
    closeOnce sync.Once
}

func (s *Stream) Close() {
    s.closeOnce.Do(func() { close(s.ch) })
}
```

`sync.Once` stops the double close, but it doesn't stop *sends* after the close. Senders still need to stop first (Cause 1 or 2).

## Cause 4: sending after shutdown in a long-lived component

Servers and pub/sub types often close an internal channel in `Shutdown()` while request handlers still call `Publish()`. Use a mutex-protected `closed` flag that both `Publish` and `Close` check, so the check and the send can't interleave with the close:

```go
func (b *Bus) Publish(e Event) bool {
    b.mu.RLock()
    defer b.mu.RUnlock()
    if b.closed {
        return false
    }
    b.ch <- e   // may block; with a full channel use select + a done channel instead
    return true
}

func (b *Bus) Close() {
    b.mu.Lock()
    defer b.mu.Unlock()
    if !b.closed {
        b.closed = true
        close(b.ch)
    }
}
```

Keep in mind that a `Publish` blocked on a full channel holds the read lock, so `Close` waits for it. If that can't happen in your design, make the send non-blocking or buffered.

## Don't recover from it

Catching the panic with `recover()` hides a real ordering bug and can lose data. Fix who closes the channel and when.
