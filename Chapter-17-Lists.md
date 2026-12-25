# Chapter 17 · Lists

[Previous chapter](Chapter-15-Scope-and-Lifetime) · [Course contents](Tutorial) · [Next chapter](Chapter-18-Sets)

## Introduction

A list is an ordered sequence with zero-based indexing and dynamic capacity.

## Syntax

```meo
List<int64> s_scores = new List<int64>();
s_scores.add(8);
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
void main() {
    List<string> s_names = new List<string>();
    s_names.add("Bình");
    s_names.add("Đào");
    s_names.insertAt(1, "An");
    print(s_names.join(", "));
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Bình, An, Đào
```

## Behavior and semantics

Inserting at index 1 shifts the later element without overwriting it.

## Rules and restrictions

Value slots copy values. Weak entries expire automatically. Embedded entries own newly constructed objects. Structural edits during iteration can fault.

## Advanced example

Continue with [the extended examples and rules](Collections-by-Example#list-of-values). Reserve capacity before appending and compare `capacity()` with `count()`. Repeat with a weak list and observe how automatic removal affects its size. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/29_list_insert).

## Common mistakes

Reading index count() is out of bounds. That index is valid for insertAt when appending.

## Recommended usage

Check count before indexed reads when a list can be empty.

## Exercises

1. Insert, replace, and remove values, then test an out-of-range case in a separate run.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

List operations preserve order and depend on the element ownership form.
