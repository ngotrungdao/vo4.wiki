# Chapter 40a · Packages

[Previous chapter](Chapter-40-Imports-and-Modules) · [Course contents](Tutorial) · [Next chapter](Chapter-46-C-Interoperability)

## Introduction

A package is a source tree with a `vo4.toml` manifest. Application packages produce an executable. Library packages supply modules to applications and other libraries through local path dependencies.

## Syntax

```toml
[package]
name = "demo"
kind = "application"

[dependencies]
mathlib = { path = "../mathlib" }
```

Declare `kind = "library"` for a library. An application defaults to `src/<package-name>/main.vo4`. The optional `entry` field selects a relative source file inside one of the application's own module directories.

## Basic example

The repository's [local package example](https://github.com/ngotrungdao/vo4/tree/main/examples/53_local_packages) contains all four files needed:

```text
53_local_packages/
  app/vo4.toml
  app/src/demo/main.vo4
  mathlib/vo4.toml
  mathlib/src/mathlib/main.vo4
```

To recreate the compact example, use the application manifest from the syntax section as `app/vo4.toml`. Save this as `mathlib/vo4.toml`:

```toml
[package]
name = "mathlib"
kind = "library"
``` Save the library module as `mathlib/src/mathlib/main.vo4`:

```vo4
module mathlib;
public int64 answer() { return 42; }
```

Save the application module as `app/src/demo/main.vo4`:

```vo4
module demo;
import mathlib;

void main() {
    print(mathlib.answer());
}
```

Run the repository example from a Windows checkout with a built compiler, or change the `Push-Location` path to the `app` directory you created:

```powershell
$vo4c = (Resolve-Path .\dist\vo4c.exe).Path
Push-Location .\examples\53_local_packages\app
try {
    & $vo4c build
    if ($LASTEXITCODE -eq 0) { & .\build\demo.exe }
} finally { Pop-Location }
```

Expected output: `42`. The repository uses its own exported function to produce the same result.

## Behavior and semantics

The build starts in the application package. It resolves dependency paths relative to each declaring manifest, loads reachable module source, and writes the application's executable under `build/`. An application can import its own modules and modules exposed by directly declared library dependencies.

## Rules and restrictions

- Put each module under an immediate child of `src/`, with matching case and a module declaration in every reachable source file.
- A dependency path names the package directory containing `vo4.toml`. The dependency key matches that package's declared name.
- Duplicate visible module names, dependency cycles, unknown manifest fields, and application dependencies where a library is required are errors.
- Local paths are implemented. Git dependencies and standalone library builds remain planned.

## Advanced example

After building a local application, run `vo4c update` in its package directory to generate or refresh `vo4.lock`. Run `vo4c build --locked` to require a current lockfile. Local source edits are compiled on the next build. Changes to the dependency graph require refreshing an existing lockfile. See the [native package example](https://github.com/ngotrungdao/vo4/tree/main/examples/55_native_package) for libraries configured through a manifest.

## Common mistakes

Do not run package commands from a parent directory that has no manifest. If the build cannot find a module, inspect both the manifest dependency and the module's source directory. Fix the path before changing imports. An import refers to a module name, which can differ from its package name.

## Recommended usage

Use separate libraries when several applications need the same code. Keep paths relative and give modules distinct names within the same dependency scope.

## Exercises

1. Add a function to the library, export it, and call it from the application.
2. Generate the lockfile and run a locked build. Change the dependency graph, observe the locked-build error, and refresh the lockfile.
3. Add a second library with a conflicting module name and read the diagnostic.

## Summary

A package defines build inputs and dependency scope. Modules define names inside that scope. The application package determines the entry point and executable.
