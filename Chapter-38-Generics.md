# Chapter 38 · Generics

[Previous chapter](Chapter-37-Closures-and-Callbacks) · [Course contents](Tutorial) · [Next chapter](Chapter-39-Error-Handling)

## Introduction

A generic declaration describes reusable behavior over type arguments.

## Syntax

```meo
T identity<T : value>(T v_input) { return v_input; }
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
T identity<T : value>(T v_input) {
    T v_copy = v_input;
    return v_copy;
}

void main() {
    print(identity<int64>(42));
    string v_name = "Bình";
    print(identity(`Xin chào, ${v_name}!`));
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
42
Xin chào, Bình!
```

## Behavior and semantics

The compiler specializes the declaration for the inferred or explicit argument type.

## Rules and restrictions

A constraint limits compatible arguments. The compiler can infer an argument when enough information is available. Some generic features have additional constraints.

## Advanced example

Continue with [the extended examples and rules](Functions#generic-functions-and-callable-values). Try a generic function constrained by `hashable` and call it with a supported set key. Compare it with a value constraint that accepts a broader set of data. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/43_generic_functions).

## Common mistakes

Using a class type where T requires a value violates the constraint.

## Recommended usage

Choose the narrowest useful constraint for the required operations.

## Exercises

1. Call identity with both text and an integer, then try an incompatible type.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Generic declarations are checked and specialized using eligible type arguments.
