# Chapter 10 · Operators

[Previous chapter](Chapter-09-Nullable-Types) · [Course contents](Tutorial) · [Next chapter](Chapter-11-Type-Checking-and-Conversions)

## Introduction

Operators combine operands and group by precedence.

## Syntax

```meo
v_total + v_tax
v_total - v_discount
v_count * v_price
v_total / v_count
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

The quotient and remainder split a total into equal shares and leftovers.

## Rules and restrictions

Multiplication, division, and remainder bind before addition and subtraction. Integer division truncates toward zero. Integer overflow, underflow, and division by zero raise an uncatchable arithmetic fault after runtime cleanup. Wrapping and saturating operations are not implemented. Logical operators short-circuit. Flag operations have their own rules.

## Advanced example

Continue with [the extended examples and rules](Control-Flow-and-Operators). Use `v_people > 0 && v_candies % v_people == 0` to guard the remainder. Then run the expression with a zero divisor and verify that the guarded branch is skipped. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/03_control_flow).

## Common mistakes

Using `x` or `:` for multiplication or division is outdated syntax. Integer division by zero faults. A typed catch does not handle that fault.

## Recommended usage

Put grouping in parentheses when the intended evaluation order needs explanation.

## Exercises

1. Calculate a unit price both as an integer and as a float, then alter a calculation with parentheses.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Use `*` and `/` for arithmetic and use parentheses to express intended grouping.
