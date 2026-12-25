# Chapter 2 · Installation

[Previous chapter](Chapter-01-Introduction) · [Course contents](Tutorial) · [Next chapter](Chapter-03-Hello-World)

## Introduction

The Windows build uses Python 3.8 or newer and a Clang/LLD toolchain with a MinGW-w64 sysroot.

## Syntax

```powershell
python .\scripts\build.py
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

The driver finds Clang, LLD, the MinGW sysroot, and `stdlib/` beside the compiler when producing the executable.

## Rules and restrictions

Place `llvm/bin/clang.exe`, `llvm/bin/ld.lld.exe`, `llvm/lib/`, `mingw/include`, and `mingw/lib` under `dist/`. Keep `meo.exe` and `stdlib/` together.

## Advanced example

Continue with [the extended examples and rules](Getting-Started). For a Linux checkout use the repository’s experimental Linux build steps, which select a Linux Clang with `--clang` and `MEO_CLANG` when invoking the driver.

## Common mistakes

A missing `clang.exe` or a WindowsApps Python alias can prevent the build. Check the actual Python and Clang paths.

## Recommended usage

Build from the repository root and keep the compiler, standard library, and bundled toolchain together.

## Exercises

1. Build Meo, compile the sample, then locate both generated files.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A working toolchain includes the Meo driver, its standard library, and the Clang backend.
