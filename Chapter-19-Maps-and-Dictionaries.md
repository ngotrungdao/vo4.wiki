# Chapter 19 · Maps and Dictionaries

[Previous chapter](Chapter-18-Sets) · [Course contents](Tutorial) · [Next chapter](Chapter-20-Enumerations-and-Flags)

## Introduction

A map associates a unique key with a value, weak observation, or embedded child.

## Syntax

```meo
Map<string, int64> s_scores = new Map<string, int64>();
s_scores["An"] = 9;
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
void main() {
    Map<string, int64> s_scores = new Map<string, int64>();
    s_scores.insert("Bình", 7);
    s_scores["An"] = 9;
    s_scores["Bình"] = 8;
    for (string v_name in s_scores) {
        print(`${v_name}: ${s_scores[v_name] ?? 0}`);
    }
    print(s_scores.containsKey("Đào"));
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Bình: 8
An: 9
false
```

## Behavior and semantics

Updating a present key keeps its position. Missing lookups use the fallback in the loop or caller.

## Rules and restrictions

insert requires a new key. Indexed assignment can update a value or weak entry. A missing read yields null. containsKey distinguishes missing from a stored nullable value.

## Advanced example

Continue with [the extended examples and rules](Collections-by-Example#value-map). Store objects as weak values and verify that destroying a target removes its entry. Compare with a value map whose key remains present with a nullable payload. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/38_value_maps).

## Common mistakes

Calling insert twice with the same key faults. Use indexed assignment for updates where supported.

## Recommended usage

Use containsKey when a stored null has different meaning from a missing key.

## Exercises

1. Write a word frequency map and iterate over key-value pairs.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Choose a map when lookup depends on a key rather than an index.
