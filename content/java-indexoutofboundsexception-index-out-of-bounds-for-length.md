---
error: "java.lang.IndexOutOfBoundsException: Index 0 out of bounds for length 0"
error_full: |
  Exception in thread "main" java.lang.IndexOutOfBoundsException: Index 0 out of bounds for length 0
  	at java.base/jdk.internal.util.Preconditions.outOfBounds(Preconditions.java:64)
  	at java.base/jdk.internal.util.Preconditions.outOfBoundsCheckIndex(Preconditions.java:70)
  	at java.base/jdk.internal.util.Preconditions.checkIndex(Preconditions.java:266)
  	at java.base/java.util.Objects.checkIndex(Objects.java:359)
  	at java.base/java.util.ArrayList.get(ArrayList.java:427)
  	at com.example.Main.main(Main.java:12)
cat: java
description: "You called `get`, `set` or `remove` on a List (usually an ArrayList) with an index that doesn't exist. Valid indexes are 0 to size() - 1, so any index on an empty list fails."
tldr: "Check the list before indexing: `if (!list.isEmpty()) list.get(0)`. Loop with `i < list.size()` (not `<=`), or use a for-each loop. `new ArrayList<>(10)` has size 0, not 10: use `add()`, not `set(i, ...)`. To remove while looping use `list.removeIf(...)` or an Iterator."
keywords: java indexoutofboundsexception index 0 out of bounds for length 0 arraylist get empty list index size checkindex preconditions outofbounds list set remove loop
related: [java-arrayindexoutofboundsexception, java-stringindexoutofboundsexception, java-concurrentmodificationexception]
---
## What it means

A `List` index must satisfy `0 <= index < list.size()`. The message tells you both numbers: `Index 3 out of bounds for length 3` means you asked for the 4th element of a 3-element list. `Index 0 ... length 0` means the list is empty.

On Java 8 the same error reads `IndexOutOfBoundsException: Index: 0, Size: 0`. For plain arrays you get [ArrayIndexOutOfBoundsException](/java/java-arrayindexoutofboundsexception/) instead, and for strings [StringIndexOutOfBoundsException](/java/java-stringindexoutofboundsexception/).

Find your line: the first stack frame in your own package (`Main.java:12` above), not the JDK frames.

## Cause 1: the list is empty

```java
List<User> users = repo.findByEmail(email);
User u = users.get(0);          // empty result -> Index 0 out of bounds for length 0
```

Check first, or use a stream:

```java
if (users.isEmpty()) {
    throw new NotFoundException(email);
}
User u = users.get(0);

// or
Optional<User> u = users.stream().findFirst();
```

On Java 21+, `users.getFirst()` exists but throws `NoSuchElementException` on an empty list, so you still need the check.

## Cause 2: off-by-one loop

```java
for (int i = 0; i <= list.size(); i++) {   // last iteration: Index n for length n
    System.out.println(list.get(i));
}
```

Use `<`, or a for-each loop:

```java
for (String item : list) {
    System.out.println(item);
}
```

The same applies to `list.get(list.size())`: the last element is `list.get(list.size() - 1)`.

## Cause 3: capacity is not size

```java
List<Integer> nums = new ArrayList<>(10);
nums.set(0, 5);      // Index 0 out of bounds for length 0
```

The constructor argument is the initial *capacity* (internal storage); the list is still empty. Use `add()`, or create a list that really has 10 elements:

```java
List<Integer> nums = new ArrayList<>(Collections.nCopies(10, 0));
nums.set(0, 5);      // OK
```

`list.add(index, value)` also throws if `index > size()`.

## Cause 4: removing by index inside a loop

```java
for (int i = 0; i < n; i++) {     // n captured before the loop
    if (list.get(i) < 0) list.remove(i);
}
```

After a removal the list is shorter, so later indexes overflow (and elements get skipped). Use:

```java
list.removeIf(x -> x < 0);
```

Removing inside a for-each loop throws [ConcurrentModificationException](/java/java-concurrentmodificationexception/) instead.

## Cause 5: parallel lists of different lengths

```java
for (int i = 0; i < names.size(); i++) {
    System.out.println(names.get(i) + " " + ages.get(i));   // ages is shorter
}
```

Loop to the smaller size, or better, keep related data in one object (`List<Person>`) instead of parallel lists:

```java
int n = Math.min(names.size(), ages.size());
for (int i = 0; i < n; i++) { ... }
```

## Debugging tip

Log the size right before the failing call (`System.out.println(list.size())`) or set a breakpoint on the exception in your IDE; the list is often empty because an earlier query, parse or filter returned nothing.
