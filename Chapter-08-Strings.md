# Chapter 8 · Strings

[Previous chapter](Chapter-07-Primitive-Types) · [Course contents](Tutorial) · [Next chapter](Chapter-09-Nullable-Types)

## Introduction

Strings store UTF-8, support interpolation, and expose search and transformation methods.

## Syntax

```meo
string v_name = "Bình";
string v_greeting = `Hello, ${v_name}!`;
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
void main() {
    string v_name = "Bình";
    string v_greeting = " Chào " + v_name + "! ";
    print(v_greeting.trim());
    print(v_greeting.contains(v_name));
    print(v_greeting.replaceAll(v_name, "An").trim());
    print(v_name.byteLength());
    print(v_name.codePointCount());
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Chào Bình!
true
Chào An!
5
4
```

## Behavior and semantics

Concatenation creates a new value. Search and trimming read existing values and leave the source string intact.

## Rules and restrictions

Double quotes delimit plain text. Backticks delimit templates. String operations return values. Slices use code-point indexes and an exclusive end.

## Advanced example

Continue with [the extended examples and rules](Strings-Enums-and-Structs#strings). Use `indexOf` to locate a substring and pass its code-point offset to `slice`. Test the calculation with an accented character before the match. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/23_string_operations).

## Common mistakes

Using byteLength as a character index can produce an invalid slice bound.

## Recommended usage

Use explicit byte counts for I/O and code-point indexes for string operations.

## Exercises

1. Trim a name, interpolate it into a greeting, and compare its byte and code-point counts.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A string value is immutable even though a variable holding it can be reassigned.
