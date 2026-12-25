# Chapter 47 · Native Compilation

[Previous chapter](Chapter-46-C-Interoperability) · [Course contents](Tutorial) · [Next chapter](Chapter-48-Testing-and-Debugging)

## Introduction

The compiler lowers Meo to C and invokes a backend for executable builds.

## Syntax

```meo
meo source.meo
meo --emit-c source.meo output.c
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

The basic example produces one line. Use `--emit-c` with the same source to inspect the generated program.

## Rules and restrictions

Use --emit-c to inspect generated C without building an executable. Backend availability and targets depend on the host workflow.

## Advanced example

Continue with [the extended examples and rules](Native-Interoperability-and-Development#compilation-pipeline). Run `--emit-c` on a multi-file program and provide an explicit `.c` output path. The source files still go through compilation and semantic checks.

## Common mistakes

Pointing a Windows build at a Linux Clang without the matching sysroot supplies the wrong backend.

## Recommended usage

Use --emit-c when isolating a compiler issue from a native backend issue.

## Exercises

1. Emit C for the example, then compile normally and compare the generated files.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

The translation and native compilation steps can be inspected independently.
