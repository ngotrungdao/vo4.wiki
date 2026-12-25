# Chapter 6 · Variables and Mutability

[Previous chapter](Chapter-05-Basic-Syntax) · [Course contents](Tutorial) · [Next chapter](Chapter-07-Primitive-Types)

## Introduction

A variable is named storage whose declared type controls what can be stored.

## Syntax

```meo
Type v_name = expression;
v_name = another_expression;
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

Each assignment changes the stored value while retaining the original type.

## Rules and restrictions

Value bindings can be reassigned within their type. Strong owners bind to one freshly constructed object. Named constant declarations remain planned.

## Advanced example

Continue with [the extended examples and rules](Variables-and-Types). Observe an owner from a `w_` local, then reassign that weak local to a different owner. Compare this with an assignment between two `v_` locals. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/14_nullable_values).

## Common mistakes

Assigning an object to a second strong owner violates the ownership rules.

## Recommended usage

Choose a name and type that explain what the stored value represents.

## Exercises

1. Track a quantity across three assignments and compare it with a separately copied value.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Changing a value does not change its declared type or ownership category.
