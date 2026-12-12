---
error: "missing return"
error_full: |
  ./main.go:12:1: missing return
cat: go
description: "A Go function with result types can reach its closing brace without a return statement. The compiler requires every path to end in a terminating statement."
tldr: "Add a final `return` after the last if/switch/loop (e.g. `return \"\", fmt.Errorf(\"not found\")`), or give switch statements a `default` case that returns. An endless `for {}` loop or a `panic(...)` also counts as terminating."
keywords: go golang missing return missing return at end of function terminating statement if else switch default for loop panic compiler error function result
related: [go-declared-and-not-used, go-undefined, go-multiple-value-in-single-value-context]
---
## What it means

If a function declares results, the Go spec requires its body to end in a *terminating statement*. The compiler doesn't analyse values or conditions; it only checks the structure. If it can't prove the end of the function is unreachable, it reports `missing return` at the closing brace (line:1 is the `}`).

Terminating statements include:

- `return` or `goto`
- a call to `panic(...)`
- an `if` with an `else` where both branches terminate
- a `for` loop with no condition and no `break` that refers to it
- a `switch`/`select` with a `default` case (for switch) where every case ends in a terminating statement and there's no `break`

## Cause 1: if without else

```go
func sign(n int) string {
    if n < 0 {
        return "negative"
    } else if n > 0 {
        return "positive"
    } else if n == 0 {
        return "zero"
    }
}   // missing return: compiler doesn't know the conditions cover everything
```

Fix 1: make the last branch unconditional, or return after the chain:

```go
func sign(n int) string {
    if n < 0 {
        return "negative"
    }
    if n > 0 {
        return "positive"
    }
    return "zero"
}
```

## Cause 2: switch without default

```go
func color(c Light) string {
    switch c {
    case Red:
        return "red"
    case Green:
        return "green"
    }
}   // missing return, even if Red/Green are the only constants
```

Fix 2: add a `default`, or a return after the switch:

```go
    default:
        return "unknown"
    }
}
```

If the value can truly never occur, `panic(fmt.Sprintf("unknown light %d", c))` in the default case is idiomatic.

## Cause 3: loop with a condition

```go
func find(xs []int, v int) int {
    for i, x := range xs {
        if x == v {
            return i
        }
    }
}   // missing return: the loop can finish
```

Fix 3: return a "not found" value after the loop:

```go
    return -1
}
```

For functions returning an error, return the zero value plus an error:

```go
func load(id string) (*User, error) {
    for _, u := range users {
        if u.ID == id {
            return u, nil
        }
    }
    return nil, fmt.Errorf("user %q not found", id)
}
```

## Cause 4: a break in an infinite loop

`for { ... }` alone is terminating, but a `break` inside that targets the loop makes it non-terminating:

```go
for {
    if done() {
        break           // loop can exit, so code after it is reachable
    }
}
// need a return here
```

Replace `break` with a `return`, or add a return after the loop.

## Cause 5: log.Fatal or os.Exit at the end

`log.Fatal(...)` and `os.Exit(1)` stop the program, but the compiler treats them as ordinary calls. Only the built-in `panic` counts. Add `return` after them, or use `panic`.

## Named results

With named results, a bare `return` is enough:

```go
func split(sum int) (x, y int) {
    x = sum * 4 / 9
    y = sum - x
    return
}
```

But the `return` statement itself is still required.
