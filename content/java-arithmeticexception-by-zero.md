---
error: "java.lang.ArithmeticException: / by zero"
error_full: |
  Exception in thread "main" java.lang.ArithmeticException: / by zero
  	at com.example.Stats.average(Stats.java:12)
  	at com.example.Main.main(Main.java:5)
cat: java
description: "Your code divided an integer (int or long) by zero, or used % with a zero divisor. Integer division by zero always throws in Java; floating-point division does not."
tldr: "Check the divisor before dividing: `if (count == 0) return 0; return total / count;`. If a fractional result is fine, divide as double (`(double) total / count`), which gives Infinity/NaN instead of throwing. For BigDecimal's \"Non-terminating decimal expansion\", pass a scale and rounding mode: `a.divide(b, 2, RoundingMode.HALF_UP)`."
keywords: java arithmeticexception / by zero divide by zero int long modulo average empty list bigdecimal non-terminating decimal expansion integer division
related: [java-numberformatexception-for-input-string, java-nullpointerexception, java-arrayindexoutofboundsexception]
---
## What it means

The JVM throws `ArithmeticException: / by zero` when the right-hand side of an **integer** `/` or `%` is `0`. This applies to `int`, `long`, `short`, `byte` and `char` operands.

```java
int a = 10, b = 0;
int x = a / b;   // ArithmeticException: / by zero
int y = a % b;   // same exception
```

Floating-point math follows IEEE 754 and does **not** throw:

```java
double d = 10.0 / 0;   // Infinity
double n = 0.0 / 0;    // NaN
```

The stack trace line points to the exact division. The usual question is *why* the divisor was zero.

## Cause 1: averaging an empty collection

```java
int average(List<Integer> scores) {
    int sum = 0;
    for (int s : scores) sum += s;
    return sum / scores.size();   // size() is 0 for an empty list
}
```

### Fix 1: guard the divisor

```java
int average(List<Integer> scores) {
    if (scores.isEmpty()) return 0;          // or throw a clear exception
    int sum = 0;
    for (int s : scores) sum += s;
    return sum / scores.size();
}
```

Or use streams, which return an `OptionalDouble` instead of dividing by zero:

```java
double avg = scores.stream()
        .mapToInt(Integer::intValue)
        .average()
        .orElse(0.0);
```

## Cause 2: integer division that truncates to zero first

```java
int percent = 100 / (done / total);   // done=3, total=10 → 3/10 == 0 → / by zero
```

`done / total` is integer division, so anything below 1 becomes `0`.

### Fix 2: reorder or use floating point

```java
int percent = done * 100 / total;              // multiply first
double ratio = (double) done / total;          // cast before dividing
```

## Cause 3: modulo with a zero value

`%` throws the same exception, which often shows up in "every N items" logic or hashing:

```java
if (i % batchSize == 0) flush();   // batchSize read from config as 0
```

### Fix 3: validate configuration early

```java
if (batchSize <= 0) {
    throw new IllegalArgumentException("batchSize must be > 0, got " + batchSize);
}
```

Failing at startup with a clear message is much easier to debug than an `ArithmeticException` deep in a loop.

## Cause 4: BigDecimal division

`BigDecimal` throws a different `ArithmeticException` when the exact result can't be represented:

```
java.lang.ArithmeticException: Non-terminating decimal expansion; no exact representable decimal result.
```

```java
new BigDecimal("1").divide(new BigDecimal("3"));   // throws
```

### Fix 4: give a scale and rounding mode

```java
import java.math.RoundingMode;

BigDecimal r = new BigDecimal("1").divide(new BigDecimal("3"), 2, RoundingMode.HALF_UP); // 0.33
```

Dividing a `BigDecimal` by `BigDecimal.ZERO` still throws, so check `b.signum() == 0` first.

## Related ArithmeticException messages

- `BigInteger divide by zero`: `BigInteger.divide` / `mod` with a zero argument.
- `integer overflow` / `long overflow`: thrown by `Math.addExact`, `Math.multiplyExact`, `Math.toIntExact` when the result doesn't fit.

## Don't catch it as normal control flow

Wrapping the division in `try { ... } catch (ArithmeticException e)` works, but an explicit `if (divisor == 0)` check is clearer and faster, and it makes you decide what the result *should* be for that case.
