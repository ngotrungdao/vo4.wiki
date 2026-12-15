# Chapter 3 · Hello World

[Previous chapter](Chapter-02-Installation) · [Course contents](Tutorial) · [Next chapter](Chapter-04-Program-Structure)

## Introduction

A first program shows the entry point, a literal, and a call to print.

## Syntax

```vo4
void main() { print("Hello, VO4!"); }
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

The entry point runs once. `print` emits the literal and a newline.

## Rules and restrictions

Save .vo4 files as UTF-8. Wrap text literals in double quotes and terminate the call with a semicolon.

## Advanced example

Continue with [the extended examples and rules](Getting-Started). Add a helper returning an `int64` and interpolate its result in a backtick template. That combines an expression, a function call, and UTF-8 output.

## Common mistakes

Using Main instead of main changes the identifier and leaves the program without its entry point.

## Recommended usage

Keep the first program small enough to check the toolchain independently of your application logic.

## Exercises

1. Print two lines and interpolate an integer into the second.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

The body of main is the first code the user sees run.
