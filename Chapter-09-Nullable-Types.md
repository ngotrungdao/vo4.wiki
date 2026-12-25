# Chapter 9 · Nullable Types

[Previous chapter](Chapter-08-Strings) · [Course contents](Tutorial) · [Next chapter](Chapter-10-Operators)

## Introduction

Nullable values represent either a present value or absence.

## Syntax

```meo
import std.console { print };
int64? v_score;
v_score = 0;
print(v_score ?? 5);
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
string? tìm_tên(bool v_tìm_thấy) {
    if (v_tìm_thấy) {
        return `Mực`;
    }
    return null;
}

void main() {
    int64? v_điểm;
    print(`Điểm ban đầu: ${v_điểm ?? 0}`);
    v_điểm = 42;
    print(`Điểm mới: ${v_điểm}`);

    string? v_tên = tìm_tên(false);
    print(v_tên ?? "Chưa có tên");
    v_tên = tìm_tên(true);
    print(v_tên ?? "Chưa có tên");
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Điểm ban đầu: 0
Điểm mới: 42
Chưa có tên
Mực
```

## Behavior and semantics

The missing result follows the fallback path. Passing a present string preserves its content.

## Rules and restrictions

T? can hold null for supported value types. Zero, false, and empty text count as present. The fallback is evaluated only on absence.

## Advanced example

Continue with [the extended examples and rules](Variables-and-Types#defaults-null-and-explicit-conversion). Store a nullable value in a map and compare `containsKey` with an indexed lookup. A present key can have a null payload. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/14_nullable_values).

## Common mistakes

Calling a string method directly on string? is rejected. Coalesce to a string first.

## Recommended usage

Choose a fallback only if absence and the fallback mean the same thing to the caller.

## Exercises

1. Test the output of a nullable counter with both null and zero.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Nullability is about presence. Weak object expiration follows separate lifetime rules.
