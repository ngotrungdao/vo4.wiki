# Chapter 49 · Performance

[Previous chapter](Chapter-48-Testing-and-Debugging) · [Course contents](Tutorial) · [Next chapter](Chapter-50-Practical-Applications)

## Introduction

Performance depends on work done in the program, including allocation, copying, and growth.

## Syntax

```meo
import std.console { print };
s_items.reserve(16);
print(s_items.capacity() >= 16);
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
void main() {
    List<string> s_names = new List<string>();
    s_names.reserve(16);
    print(s_names.capacity());
    print(s_names.count());
    s_names.add("Bình");
    s_names.add("An");
    print(s_names.join(", "));
    s_names.clear();
    print(s_names.capacity());
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
16
0
Bình, An
0
```

## Behavior and semantics

The sample checks that reservation affects capacity before adding any values.

## Rules and restrictions

Reserve sets minimum capacity without inserting elements. Strings and structs containing strings can require storage when copied.

## Advanced example

Continue with [the extended examples and rules](Native-Interoperability-and-Development#performance). Compare repeated appends with and without a reservation. Use the same inputs so you can compare capacity and timing independently. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/32_list_reserve).

## Common mistakes

Confusing capacity with count can lead to out-of-range indexing.

## Recommended usage

Measure a representative workload before changing data representation.

## Exercises

1. Append the same number of entries with and without reserve. Record count and capacity, then compare timing over repeated runs.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Measure representative workloads and choose changes that preserve behavior.
