# Chapter 1 · Introduction

[Course contents](Tutorial) · [Next chapter](Chapter-02-Installation)

## Introduction

A Meo program is compiled to C, then the backend builds an executable. Managed objects follow deterministic ownership.

## Syntax

```meo
import std.console { print };
void main() { print("Hello"); }
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
void main() { print("Hello, Meo!"); }
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Hello, Meo!
```

## Behavior and semantics

`print` is imported from `std.console`. It formats the value and appends a newline.

## Rules and restrictions

An executable has one parameterless void main().

## Advanced example

Continue with [the extended examples and rules](Getting-Started). Build the program once normally and once with `--emit-c`. Compare the generated C file and executable to see which stage each command reaches.

## Common mistakes

Expecting the compiler to run the program. Run the emitted executable as a separate step.

## Recommended usage

Run the small command-line examples first and inspect their output before moving on to larger programs.

## Exercises

1. Change the greeting to include a numeric calculation.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

The source, generated C, and executable are distinct build artifacts.
