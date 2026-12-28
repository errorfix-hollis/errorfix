---
error: "import cycle not allowed"
error_full: |
  package example.com/app
  	imports example.com/app/a
  	imports example.com/app/b
  	imports example.com/app/a: import cycle not allowed
cat: go
description: "Two or more Go packages import each other, directly or through others, and Go doesn't allow that. Move the shared types to a third package, or replace one of the imports with a small interface."
tldr: "Read the `imports` chain: the package that appears twice closes the loop. Break one link: move the types both packages need into a new package (for example `model`), or have the lower-level package accept an interface instead of importing the other one. For `import cycle not allowed in test`, change the test to `package b_test`."
keywords: golang import cycle not allowed in test circular dependency packages imports go build interface shared types models package _test
related: [go-package-is-not-in-std, go-found-packages-in-dir, go-does-not-implement-missing-method]
---
## What it means

Go compiles a package only after everything it imports. If `a` imports `b` and `b` imports `a`, there's no valid order, so the build stops. The output shows the whole path:

```
package example.com/app
	imports example.com/app/a
	imports example.com/app/b
	imports example.com/app/a: import cycle not allowed
```

Read it from top to bottom: `a` imports `b`, and `b` imports `a` again. The cycle can also run through three or more packages. You need to remove *one* link.

To see what your packages import:

```bash
go list -f '{{.ImportPath}} -> {{join .Imports " "}}' ./...
```

## Fix 1: move shared types to their own package

The usual cause is that both packages need the same struct:

```go
// user/user.go
package user

import "example.com/app/order"

type User struct{ ID int }

func (u User) Orders() []order.Order { return order.ForUser(u) }

// order/order.go
package order

import "example.com/app/user" // cycle

type Order struct{ ID int }

func ForUser(u user.User) []Order { return nil }
```

Put the types in a package that imports neither:

```go
// model/model.go
package model

type User struct{ ID int }
type Order struct{ ID int }
```

Now `user` and `order` both import `model`. `user` may still import `order`, as long as `order` doesn't import `user`.

## Fix 2: pass less

Often the import is only there for one field. `order` doesn't need a whole `User`:

```go
func ForUser(userID int) []Order { return nil }
```

The import disappears, and the function is easier to test.

## Fix 3: use an interface

If `order` has to call something in `user`, let it describe what it needs. Go interfaces are satisfied implicitly, so `user` doesn't have to mention it:

```go
// order/order.go
package order

type Notifier interface {
	Notify(userID int, msg string) error
}

type Service struct{ N Notifier }

func (s Service) Place(userID int) error {
	return s.N.Notify(userID, "order placed")
}
```

Connect the two in `main`, which can import both:

```go
svc := order.Service{N: user.EmailNotifier{}}
```

## Fix 4: merge the packages

If two packages constantly need each other's internals, they may really be one. Files in the same package can use each other freely, without imports.

## "import cycle not allowed in test"

`go build` works, but `go test` fails:

```
package example.com/app/b
	imports example.com/app/a
	imports example.com/app/b: import cycle not allowed in test
```

The test file in `b` imports `a`, which imports `b`. Put the test in an external test package. It lives in the same folder:

```go
// b/b_test.go
package b_test

import (
	"testing"

	"example.com/app/a"
	"example.com/app/b"
)
```

Such a test can only use exported names of `b`. If you need private ones, keep those tests in a separate file with `package b` that doesn't import `a`.

## A package that imports itself

A chain with the same package on both lines means a file imports its own package, sometimes because an editor added the import automatically. Delete that import and use the names without a prefix.
