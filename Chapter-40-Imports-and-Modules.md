# Chapter 40 · Imports and Modules

[Previous chapter](Chapter-39-Error-Handling) · [Course contents](Tutorial) · [Next chapter](Chapter-40a-Packages)

## Introduction

A module groups top-level declarations under a name. An import makes declarations from another module available to the current file. An application can use modules without packaging them.

## Syntax

```meo
module app;
import geometry;
import geometry as geo;
import geometry { Point, area };
```

Write the module declaration first, then imports, then declarations. The first import exposes qualified names such as `geometry.area`. An alias supplies a different qualifier. Selective imports introduce named declarations directly into the importing file.

## Basic example

Create `demo/app/main.meo`:

```meo
module app;

import std.console { print };
import geometry as geo;
import geometry { area };

void main() {
    print(geo.area(6, 7));
    print(area(2, 3));
}
```

Create `demo/geometry/rectangle.meo`:

```meo
module geometry;

public int64 area(int64 v_width, int64 v_height) {
    return v_width * v_height;
}
```

From the Windows repository root, compile and run:

```powershell
& .\dist\meo.exe .\demo\app\main.meo
& .\demo\app\main.exe
```

Expected output:

```text
42
6
```

## Behavior and semantics

The source driver uses the entry file to find sibling module directories. Here `app` and `geometry` are both below `demo`. Only reachable modules need compiling. An import grants access to declarations exported with `public`, and it applies to the file that declares it.

## Rules and restrictions

- Match each module declaration to its directory name, including case.
- Export a function or type before another module imports it.
- Imported names and aliases must resolve without ambiguity. Imports do not make transitive package dependencies automatically visible.

## Advanced example

The [selective imports example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/20_imports) imports a struct, a class, and a function. It calls the same module through a qualifier and through directly imported names.

## Common mistakes

If you write `import geometry as geo;`, refer to `geo.area` through that import. If a declaration is missing or private, confirm that the spelling matches and that its declaring module marks it public. A source-only build does not consult a package manifest to find dependencies. Use [Packages](Chapter-40a-Packages) for that workflow.

## Recommended usage

Use qualified imports when the module name helps explain where a function comes from. Use selective imports for a small, unambiguous set of declarations.

## Exercises

1. Add a public `perimeter` function and call it using both import forms.
2. Remove `public` from `area`, read the compiler diagnostic, and restore it.
3. Add another source file in `geometry` that declares `module geometry;` and exports a helper.

## Summary

A module defines a namespace and an import controls how an exported declaration is named in the current file. Packages build on the same module rules.
