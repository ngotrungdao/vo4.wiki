# Chapter 13 · Loops

[Previous chapter](Chapter-12-Conditional-Statements) · [Course contents](Tutorial) · [Next chapter](Chapter-14-Functions)

## Introduction

A while loop repeats while a condition holds. A for-in loop walks a collection.

## Syntax

```text
while (condition) { ... }
for (Type v_item in collection) { ... }
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
class Entry {
    int64 v_number;

    constructor(int64 v_number) {
        this.v_number = v_number;
    }
}

void main() {
    List<embed Entry> s_entries = new List<embed Entry>();
    s_entries.add(new Entry(10));
    s_entries.add(new Entry(20));

    for (Entry w_entry in s_entries) {
        print(w_entry?.v_number ?? 0);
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
10
20
```

## Behavior and semantics

The iteration binding represents the current element, with weak observation for class objects.

## Rules and restrictions

continue skips to the next iteration. break exits the current loop. Object entries are observed through weak bindings.

## Advanced example

Continue with [the extended examples and rules](Control-Flow-and-Operators). Iterate a map with two bindings for key and value. Use a weak binding for an object value and a value binding for a string key. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/21_list_iteration).

## Common mistakes

A continue before the counter update can leave a while loop stuck.

## Recommended usage

Save structural edits for after collection iteration.

## Exercises

1. Sum only positive items in a list, then stop at a threshold.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Match the loop to the source of repetition and make progress on every continuing path.
