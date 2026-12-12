---
error: "not enough arguments in call to"
error_full: |
  ./main.go:14:21: not enough arguments in call to store.Save
  	have (string)
  	want (context.Context, string)
  ./main.go:20:12: too many arguments in call to greet
  	have (string, int)
  	want (string)
cat: go
description: "A function or method is called with a different number of arguments than its signature declares. Common after a dependency upgrade changed the signature, or when calling a method expression without its receiver."
tldr: "Compare the `have` and `want` lines and pass exactly the parameters in `want`, e.g. add the missing `ctx`: `store.Save(ctx, name)`. If a library update changed the signature, check its changelog or pin the old version with `go get example.com/lib@v1.2.3`. To pass a slice to a variadic parameter, use `f(xs...)`."
keywords: go golang not enough arguments in call to too many arguments in call to have want function signature context.Context method expression variadic ... go get upgrade breaking change
related: [go-multiple-value-in-single-value-context, go-cannot-use-as-value-in-assignment, go-undefined]
---
## What it means

Go has no default or optional parameters and no overloading, so every call must supply exactly one argument per parameter (variadic parameters excepted). The compiler prints both sides:

- `have (...)`: the types of the arguments you passed
- `want (...)`: the parameter types the function declares

The fix is almost always to make `have` match `want`.

## Cause 1: the signature changed (often after an upgrade)

You (or a dependency) added a parameter, very often a `context.Context`:

```go
// before
func (s *Store) Save(name string) error
// after
func (s *Store) Save(ctx context.Context, name string) error
```

Fix 1: update every call:

```go
ctx := context.Background()   // or the request's ctx: r.Context()
if err := store.Save(ctx, name); err != nil {
    return err
}
```

If a third-party module did this, it's a breaking change. See what changed:

```bash
go list -m all | grep example.com/lib       # current version
go doc example.com/lib.Store.Save           # current signature
```

Then update your code, or pin the previous version until you can:

```bash
go get example.com/lib@v1.4.2
go mod tidy
```

## Cause 2: Go has no default parameters

Coming from Python or JavaScript, it's easy to expect trailing arguments to be optional. Use one of the idiomatic patterns instead:

```go
// options struct
type Opts struct{ Timeout time.Duration; Retries int }
func Fetch(url string, o Opts) error

Fetch(url, Opts{})                    // zero values as defaults

// or functional options
func NewClient(opts ...Option) *Client
```

## Cause 3: method expression instead of method value

`T.Method` (on the type) is a function whose first parameter is the receiver. `v.Method` (on a value) has the receiver already bound:

```go
type Greeter struct{ name string }
func (g Greeter) Hello(to string) string { return g.name + " says hi to " + to }

f := Greeter.Hello
f("Bob")                    // not enough arguments: want (Greeter, string)
f(Greeter{"Ann"}, "Bob")    // ok

g := Greeter{"Ann"}
h := g.Hello
h("Bob")                    // ok
```

## Cause 4: multi-value return passed with other arguments

You can pass a multi-value call directly only if it's the *only* argument: `f(g())` works when `g` returns exactly what `f` wants. Mixing it with other arguments, like `f(x, g())`, is a compile error. Assign first:

```go
a, b := g()
f(x, a, b)
```

## Cause 5: variadic functions and slices

A variadic parameter accepts zero or more values. To pass an existing slice, spread it with `...`:

```go
func sum(nums ...int) int
xs := []int{1, 2, 3}
sum(xs...)        // ok
sum(1, xs...)     // compile error: can't mix individual values and a spread slice
```

## Cause 6: too many arguments to fmt-like wrappers

`too many arguments in call to` also appears when calling your own wrapper that takes a plain `string` with format arguments. Make the wrapper variadic:

```go
func logf(format string, args ...any) {
    log.Printf(format, args...)
}
```

## Cause 7: shadowed or duplicate names

A local variable or a different package's function with the same name can be the thing you're calling. Hover in your editor, or run `go doc` on the name, to confirm which signature the compiler sees.
