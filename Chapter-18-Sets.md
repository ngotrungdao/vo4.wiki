# Chapter 18 · Sets

[Previous chapter](Chapter-17-Lists) · [Course contents](Tutorial) · [Next chapter](Chapter-19-Maps-and-Dictionaries)

## Introduction

A set stores unique elements and supports membership and set algebra.

## Syntax

```meo
Set<string> s_names = new Set<string>();
s_names.add("An");
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
void main() {
    Set<string> s_names = new Set<string>();
    print(s_names.add("Bình"));
    print(s_names.add("An"));
    print(s_names.add("Bình"));
    for (string v_name in s_names) {
        print(v_name);
    }
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
true
true
false
Bình
An
```

## Behavior and semantics

Adding a duplicate reports failure to insert and preserves the original entry.

## Rules and restrictions

Value sets use value equality. Object sets use identity. Union, intersection, and difference write into a supplied destination.

## Advanced example

Continue with [the extended examples and rules](Collections-by-Example#set-membership-and-set-operations). Compute the union of two sets into a third set, then reuse the destination for an intersection. Observe which values survive and in what order. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/42_sets).

## Common mistakes

Duplicate add returns false. It does not create a second element. Embedded set algebra supplies a weak result destination.

## Recommended usage

Use the Boolean return from add when detecting a newly observed element.

## Exercises

1. Build two sets and check the count and order after each algebra operation.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Set membership and set algebra solve uniqueness and grouping problems.
