# Chapter 21 · Structs

[Previous chapter](Chapter-20-Enumerations-and-Flags) · [Course contents](Tutorial) · [Next chapter](Chapter-22-Classes-and-Objects)

## Introduction

A struct groups fields into one value. Assignment, arguments, and returns copy the value.

## Syntax

```meo
struct Point { int64 v_x; int64 v_y; }
Point v_point = Point(1, 2);
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
struct Điểm {
    int64 _v_x;

    constructor(int64 v_x) {
        this._v_x = v_x;
    }

    int64 tọa_độ_x() {
        return this._v_x;
    }

    void dời(int64 v_khoảng_cách) {
        this._v_x = this._v_x + v_khoảng_cách;
    }
}

void main() {
    Điểm v_gốc = Điểm(10);
    Điểm v_bản_sao = v_gốc;
    v_bản_sao.dời(5);
    print(`Gốc: ${v_gốc.tọa_độ_x()}, bản sao: ${v_bản_sao.tọa_độ_x()}`);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Gốc: 10, bản sao: 15
```

## Behavior and semantics

Calling the mutating method changes the copy. The original retains its own value.

## Rules and restrictions

Fields may hold supported values, including nested structs and strings. Mutation is inferred from the method body. Mutating methods require writable storage.

## Advanced example

Continue with [the extended examples and rules](Strings-Enums-and-Structs#structs). Add a string field to a struct, copy it, and replace just the copied string. This exercises managed fields while preserving value semantics. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/17_struct_methods).

## Common mistakes

A mutating method called on a temporary struct is rejected.

## Recommended usage

Use a struct when copying state is part of the intended behavior.

## Exercises

1. Copy a point, move the copy, then compare both positions.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Structs model values with independent copies rather than shared managed identity.
