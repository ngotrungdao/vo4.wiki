# Chapter 20 · Enumerations and Flags

[Previous chapter](Chapter-19-Maps-and-Dictionaries) · [Course contents](Tutorial) · [Next chapter](Chapter-21-Structs)

## Introduction

Enums model a closed set of named choices. Flags model combinations.

## Syntax

```meo
enum Status : uint8 { Pending = 1, Running, Done }
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
enum Status : uint8 {
    Pending = 1,
    Running,
    Done
}

void main() {
    Status v_status = Status.Running;
    string v_message = switch (v_status) {
        case Status.Pending => "Waiting",
        case Status.Running => "Working",
        case Status.Done => "Finished"
    };
    print(v_message);
    print(v_status.toInt64());

    for (Status v_item in Status) {
        print(v_item.name());
    }

    try {
        Status.fromInt64(99);
    } catch (EnumConversionError v_error) {
        print("Unknown status");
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
Working
2
Pending
Running
Done
Unknown status
```

## Behavior and semantics

The switch selects a result based on the enum value and the conversion exposes the representation.

## Rules and restrictions

An enum switch can map every choice to a value. Checked conversions validate external numbers. Flags have supported combination and membership operators.

## Advanced example

Continue with [the extended examples and rules](Strings-Enums-and-Structs#enumerations). Use a flags type for permissions and test membership after combining flags. Compare the result with choosing exactly one status in an ordinary enum. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/50_enums_and_switch).

## Common mistakes

Forgetting an enum choice in a switch expression without a catch-all makes it nonexhaustive.

## Recommended usage

Use an exhaustive switch when adding a new enum member should force callers to revisit their decisions.

## Exercises

1. Add a status, then update every affected switch and test the integer conversion.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Use enums for distinct alternatives and flags for documented combinations.
