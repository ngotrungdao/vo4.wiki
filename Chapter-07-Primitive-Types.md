# Chapter 7 · Primitive Types

[Previous chapter](Chapter-06-Variables-and-Mutability) · [Course contents](Tutorial) · [Next chapter](Chapter-08-Strings)

## Introduction

Core values include int64, float32, float64, bool, and immutable UTF-8 string.

## Syntax

```vo4
int64 v_n = 42;
float32 v_ratio = 0.5;
bool v_ready = true;
```

## Basic example

Save this complete program as `lesson.vo4` in your working directory.

```vo4
void main() { print("Hello, VO4!"); }
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\vo4c.exe .\lesson.vo4
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Hello, VO4!
```

## Behavior and semantics

The sample uses typed integer and floating-point variables and a Boolean to represent different kinds of data.

## Rules and restrictions

Integer literals default to int64 and floating-point literals to float64 without a more specific numeric context. Enum representations and external C types have separate rules.

## Advanced example

Continue with [the extended examples and rules](Variables-and-Types). Convert an `int64` to `float64` with `toFloat64()` and divide by `2.0`. Compare that with `:` on two integer operands.

## Common mistakes

Writing 1 as a Boolean condition assumes a numeric truthiness rule. Use a bool expression such as v_n != 0.

## Recommended usage

Use integers for exact whole counts and floating point for continuous quantities.

## Exercises

1. Declare examples of the five core types and print their defaults and initialized values.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Use the type that represents the intended domain, then convert explicitly when needed.
