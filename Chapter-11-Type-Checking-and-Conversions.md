# Chapter 11 · Type Checking and Conversions

[Previous chapter](Chapter-10-Operators) · [Course contents](Tutorial) · [Next chapter](Chapter-12-Conditional-Statements)

## Introduction

Declarations give variables explicit types. Conversions produce a value suitable for another type.

## Syntax

```meo
v_number.toFloat64()
v_float.tryToInt64()
w_base as? Derived
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
void main() {
    int64 v_integer = "42".parseInt64();
    float32 v_single = v_integer.toFloat32();
    float64 v_double = v_integer.toFloat64();
    print(v_integer.toString());
    print(v_single.toFloat64());
    print(v_double.toFloat32().toInt64());

    float32? v_parsedSingle = "1.5".tryParseFloat32();
    float64 v_parsedDouble = "2.75".parseFloat64();
    print((v_parsedSingle ?? (0).toFloat32()).toString());
    print(v_parsedDouble.tryToInt64() ?? 0);
    print("true".parseBool().toString());

    if ("not a number".tryParseFloat64() == null) {
        print("Invalid number");
    }
    try {
        print("invalid".parseInt64());
    } catch (ConversionError v_error) {
        print("Caught conversion error");
    }

    float64 v_tiny = "5e-324".parseFloat64();
    print(v_tiny.toString().parseFloat64() == v_tiny);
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
42
42
1.5
2
true
Invalid number
Caught conversion error
true
```

## Behavior and semantics

The example distinguishes a successful conversion, an absent checked result, and a strict conversion exception.

## Rules and restrictions

Numeric conversion, parsing, and object casts use different operations. A try conversion yields null on failure. Weak casts preserve ownership.

## Advanced example

Continue with [the extended examples and rules](Variables-and-Types#casts-and-explicit-conversions). Test a base-typed reference with `is`, then compare an incompatible `as?` result with an incompatible strict `as` inside a typed catch. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/82_conversion_matrix).

## Common mistakes

Storing a nullable conversion result in a non-null variable without a fallback is rejected.

## Recommended usage

Use a nullable conversion when invalid external input is an expected possibility.

## Exercises

1. Parse three inputs and distinguish a valid zero from an invalid input.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A conversion affects its result. It leaves the original binding's type unchanged.
