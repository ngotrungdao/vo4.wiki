# Chapter 12 · Conditional Statements

[Previous chapter](Chapter-11-Type-Checking-and-Conversions) · [Course contents](Tutorial) · [Next chapter](Chapter-13-Loops)

## Introduction

A branch selects the first matching condition and skips the other bodies.

## Syntax

```text
if (condition) { ... } else if (other) { ... } else { ... }
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
void main() {
    int64 v_số_bánh_kẹo = 50;
    int64 v_lượng_người = 33;

    if (v_lượng_người <= 0) {
        print("Cần ít nhất một người.");
    } else if (v_số_bánh_kẹo < v_lượng_người) {
        print("Mỗi người nhận tối đa một chiếc.");
    } else {
        int64 v_mỗi_người = v_số_bánh_kẹo / v_lượng_người;
        int64 v_còn_lại = v_số_bánh_kẹo % v_lượng_người;
        print(`Mỗi người nhận ${v_mỗi_người} chiếc, còn lại ${v_còn_lại} chiếc.`);
    }

    int64 v_i = 0;
    while (v_i < 5) {
        v_i = v_i + 1;
        if (v_i == 2) {
            continue;
        }
        if (v_i == 4) {
            break;
        }
        print(v_i);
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
Mỗi người nhận 1 chiếc, còn lại 17 chiếc.
1
3
```

## Behavior and semantics

The first matching branch controls whether the calculation runs.

## Rules and restrictions

Conditions must be Boolean. Check safety prerequisites before operations that can fail. Switch is also supported for documented patterns.

## Advanced example

Continue with [the extended examples and rules](Control-Flow-and-Operators#choose-a-branch-with-if-else-if-and-else). Rewrite a choice among closed enum members using a switch expression. Add a member to see an exhaustiveness check. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/03_control_flow).

## Common mistakes

Using assignment where equality is intended confuses a write with a comparison. Compare with ==.

## Recommended usage

Guard inputs early and let each branch describe a distinct case.

## Exercises

1. Add one branch to handle a negative candy count and check all paths.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Order branches so they guard invalid operations before computing results.
