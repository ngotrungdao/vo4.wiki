# Chapter 2 · Installation

[Previous chapter](Chapter-01-Introduction) · [Course contents](Tutorial) · [Next chapter](Chapter-03-Hello-World)

## Introduction

The Windows build uses Python 3.8 or newer and a host TinyCC distribution.

## Syntax

```powershell
python .\scripts\build.py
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

The driver finds its bundled backend under `dist/` when producing the executable.

## Rules and restrictions

Place tcc.exe, libtcc.dll, include/, lib/, and COPYING under tiny/. Keep the backend under dist/ with the compiler.

## Advanced example

Continue with [the extended examples and rules](Getting-Started). For a Linux checkout use the repository’s experimental Linux build steps, which select a Linux backend with `--tcc` during setup and `VO4_TCC` when invoking the driver.

## Common mistakes

A missing tcc.exe or a WindowsApps Python alias can prevent the build. Check the actual Python and TinyCC paths.

## Recommended usage

Build from the repository root and keep the compiler and bundled backend together.

## Exercises

1. Build VO4, compile the sample, then locate both generated files.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A working toolchain includes the VO4 driver and its C backend.
