# Chapter 14 · Functions

[Previous chapter](Chapter-13-Loops) · [Course contents](Tutorial) · [Next chapter](Chapter-15-Scope-and-Lifetime)

## Introduction

A function names reusable behavior and declares its argument and return contract.

## Syntax

```meo
int64 add(int64 v_left, int64 v_right) { return v_left + v_right; }
```

## Basic example

Save as `main.meo`.

```meo
import std.console { print };
void main() {
    print(tổng(4));
    print(tổng(4, 5));
    print(mô_tả(v_y = 20, v_x = 10));
    print(giai_thừa(5));
}
```

Save as `tính_toán.meo`.

```meo
int64 tổng(int64 v_số) {
    return v_số;
}

int64 tổng(int64 v_a, int64 v_b) {
    return v_a + v_b;
}

string mô_tả({required int64 v_x, required int64 v_y}) {
    return `(${v_x}, ${v_y})`;
}

int64 giai_thừa(int64 v_n) {
    if (v_n == 0) { return 1; }
    return v_n * giai_thừa(v_n - 1);
}
```

```powershell
& .\dist\meo.exe .\main.meo ".\tính_toán.meo"
& .\main.exe
```

Expected output:

```text
4
9
(10, 20)
120
```

## Behavior and semantics

Argument count selects the overload, and named arguments bind by name even when call-site order differs.

## Rules and restrictions

Value parameters copy. Weak parameters observe caller-owned objects. Top-level overloads select by total argument count.

## Advanced example

Continue with [the extended examples and rules](Functions). Use a required named argument after a positional argument, then call it in a separate module through a public export. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/18_multiple_files).

## Common mistakes

Two overloads that differ only by parameter type are rejected when they have the same number of arguments.

## Recommended usage

Keep the calculation inside the function and decide how to present the result at the call site.

## Exercises

1. Write a function with a named parameter and call it from a different source file.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A function signature and its body define how each call receives arguments and returns results.
