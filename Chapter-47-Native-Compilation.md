# Chapter 47 · Native Compilation

[Previous chapter](Chapter-46-C-Interoperability) · [Course contents](Tutorial) · [Next chapter](Chapter-48-Testing-and-Debugging)

## Introduction

The compiler lowers VO4 to C and invokes a backend for executable builds.

## Syntax

```vo4
vo4c source.vo4
vo4c --emit-c source.vo4 output.c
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

The basic example produces one line. Use `--emit-c` with the same source to inspect the generated program.

## Rules and restrictions

Use --emit-c to inspect generated C without building an executable. Backend availability and targets depend on the host workflow.

## Advanced example

Continue with [the extended examples and rules](Native-Interoperability-and-Development#compilation-pipeline). Run `--emit-c` on a multi-file program and provide an explicit `.c` output path. The source files still go through compilation and semantic checks.

## Common mistakes

Pointing a Windows build at a Linux TinyCC distribution supplies the wrong backend.

## Recommended usage

Use --emit-c when isolating a compiler issue from a native backend issue.

## Exercises

1. Emit C for the example, then compile normally and compare the generated files.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

The translation and native compilation steps can be inspected independently.
