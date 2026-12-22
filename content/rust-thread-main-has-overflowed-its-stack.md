---
error: "thread 'main' has overflowed its stack"
error_full: |
  thread 'main' has overflowed its stack
  fatal runtime error: stack overflow
  Aborted (core dumped)
cat: rust
description: "Your Rust program used more stack than the thread has, usually through unbounded recursion, a huge array on the stack, or a recursive drop of a long linked list. Find the cause and fix it with heap allocation, iteration or a bigger thread stack."
tldr: "Look for recursion without a base case (rustc warns `function cannot return without recursing`). Move big arrays to the heap: `vec![0u8; N]` instead of `[0u8; N]`. Make deep recursion iterative, or run it on a thread with a larger stack: `std::thread::Builder::new().stack_size(256 * 1024 * 1024).spawn(f)?.join()`."
keywords: rust thread main has overflowed its stack fatal runtime error stack overflow recursion large array vec box stack_size thread builder linked list drop
related: [rust-called-option-unwrap-on-a-none-value, rust-borrow-of-moved-value, java-stackoverflowerror]
---
## What it means

Every thread has a fixed-size stack for local variables and function call frames. The main thread's size is set by the OS (commonly 8 MiB on Linux, 1 MiB on Windows); threads spawned with `std::thread::spawn` default to 2 MiB. When a function call needs more stack than is left, Rust hits a guard page and aborts the process with this message. It is not a panic, so it can't be caught with `catch_unwind`.

Debug builds use much more stack per call than release builds, so a program can overflow in `cargo run` and work in `cargo run --release`. Don't rely on that.

## Cause 1: infinite recursion

```rust
impl std::fmt::Display for Point {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "{}", self)   // calls fmt again, forever
    }
}
```

rustc often catches the simple cases with the `unconditional_recursion` warning: `function cannot return without recursing`. Don't ignore it.

### Fix 1

Add a base case, or in trait impls format the fields instead of `self`:

```rust
write!(f, "({}, {})", self.x, self.y)
```

To find the recursive function, run under a debugger (`rust-gdb target/debug/app`, then `bt` after the crash); the backtrace repeats the same frame.

## Cause 2: a large value on the stack

```rust
let grid = [[0u32; 2000]; 2000];   // 16 MB on the stack
```

### Fix 2

Allocate on the heap:

```rust
let grid = vec![vec![0u32; 2000]; 2000];
let flat = vec![0u32; 2000 * 2000];          // one allocation, index with y * 2000 + x
let boxed: Box<[u32]> = vec![0u32; 4_000_000].into_boxed_slice();
```

Be careful with `Box::new([0u32; 4_000_000])`: the array may be built on the stack first and then moved, so it can still overflow, especially in debug builds. The `vec!` forms avoid that.

Large structs returned by value or passed into functions are also copied on the stack; box them if they are big.

## Cause 3: deep but finite recursion

Recursive tree walks, DFS on a big graph, or recursive descent parsers on deeply nested input can exceed the stack even with correct logic.

### Fix 3a: make it iterative

```rust
let mut stack = vec![root];
while let Some(node) = stack.pop() {
    visit(node);
    stack.extend(node.children.iter());
}
```

### Fix 3b: run it on a thread with a bigger stack

```rust
fn main() {
    let child = std::thread::Builder::new()
        .stack_size(256 * 1024 * 1024)   // 256 MiB
        .spawn(run)
        .unwrap();
    child.join().unwrap();
}

fn run() {
    // your recursive code
}
```

This is common in competitive programming. The `RUST_MIN_STACK` environment variable changes the default for spawned threads, not for the main thread.

## Cause 4: dropping a long linked list

```rust
struct Node { value: i32, next: Option<Box<Node>> }
```

Dropping the head drops `next`, which drops its `next`, and so on: one stack frame per node. A list with millions of nodes overflows on drop.

### Fix 4

Implement `Drop` iteratively:

```rust
impl Drop for Node {
    fn drop(&mut self) {
        let mut next = self.next.take();
        while let Some(mut node) = next {
            next = node.next.take();
        }
    }
}
```

Or store nodes in a `Vec` and link them by index.
