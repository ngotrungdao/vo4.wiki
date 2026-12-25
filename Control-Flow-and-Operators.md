# Control Flow and Operators

[Home](Home) · [Tutorial](Tutorial) · [Language Reference](Language-Reference#expressions-and-control-flow)

Save each example as a separate UTF-8 `.meo` file. Compile and run it as shown in the [Tutorial](Getting-Started#2-write-and-run-a-program).

## Arithmetic with +, -, *, /, and %

| Operator | Operation | Example | Result |
| --- | --- | --- | --- |
| `+` | Addition | `7 + 3` | `10` |
| `-` | Subtraction | `7 - 3` | `4` |
| `*` | Multiplication | `7 * 3` | `21` |
| `/` | Division | `7 / 3` | `2` with integer operands |
| `%` | Remainder | `7 % 3` | `1` |

Meo uses `*` for multiplication and `/` for division. With integers, division truncates toward zero. Use floating-point operands when you want a fractional result. Integer overflow, underflow, division by zero, and remainder by zero raise an uncatchable arithmetic fault. Wrapping and saturating operations are not implemented.

Multiplication, division, and remainder bind more tightly than addition and subtraction. Operators at the same arithmetic precedence group left to right. Parentheses let you change the grouping. A leading minus negates a value, as in `-7`. The `+` operator also concatenates two strings.

```meo
import std.console { print };
void main() {
    print(7 + 3);
    print(7 - 3);
    print(7 * 3);
    print(7 / 3);
    print(7 % 3);
    print(-7 / 3);
    print(7.0 / 2.0);
    print(2 + 3 * 4);
    print((2 + 3) * 4);
    print(24 / 3 * 2);
    print("Chào " + "Bình");
}
```

```text
10
4
21
2
1
-2
3.5
14
20
16
Chào Bình
```

## Choose a branch with if, else if, and else

Conditions evaluate to `bool`. The first true condition runs its block. If every condition is false, the `else` block runs. Compare values with `==`, `!=`, `<`, `<=`, `>`, or `>=`. Use `=` to assign a value.

The first branch below checks the number of people before doing any division. The second handles too few candies. The last uses `/` for the whole number of candies per person and `%` for the leftovers. Adapted from the [control-flow sample](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/03_control_flow).

```meo
import std.console { print };
void chia_kẹo(int64 v_số_kẹo, int64 v_số_người) {
    if (v_số_người <= 0) {
        print("Cần ít nhất một người.");
    } else if (v_số_kẹo < v_số_người) {
        print("Mỗi người nhận tối đa một chiếc.");
    } else {
        int64 v_mỗi_người = v_số_kẹo / v_số_người;
        int64 v_còn_lại = v_số_kẹo % v_số_người;
        print(`Mỗi người nhận ${v_mỗi_người} chiếc, còn lại ${v_còn_lại} chiếc.`);
    }
}

void main() {
    chia_kẹo(50, 0);
    chia_kẹo(2, 3);
    chia_kẹo(50, 33);
}
```

```text
Cần ít nhất một người.
Mỗi người nhận tối đa một chiếc.
Mỗi người nhận 1 chiếc, còn lại 17 chiếc.
```

## Combine conditions and return early

`&&` evaluates its right side only when the left side is true. `||` evaluates its right side only when the left side is false. In `divides_evenly`, the first condition guards the remainder operation. A nonpositive share size skips it. In `classify`, `return;` exits the void function as soon as either count is negative.

```meo
import std.console { print };
bool divides_evenly(int64 v_total, int64 v_people) {
    return v_people > 0 && v_total % v_people == 0;
}

void classify(int64 v_total, int64 v_people) {
    if (v_total < 0 || v_people < 0) {
        print("invalid input");
        return;
    }
    print(divides_evenly(v_total, v_people));
}

void main() {
    classify(-1, 3);
    classify(12, 0);
    classify(12, 3);
    classify(13, 3);
}
```

```text
invalid input
false
true
false
```

## Repeat with while, continue, and break

A `while` loop tests its condition before each iteration. Here the counter advances before either early exit. `continue;` skips the remaining statements for the current iteration. `break;` ends the loop.

```meo
import std.console { print };
void main() {
    int64 v_i = 0;
    while (v_i < 5) {
        v_i = v_i + 1;
        if (v_i == 2) { continue; }
        if (v_i == 4) { break; }
        print(v_i);
    }
    print(`stopped at ${v_i}`);
}
```

```text
1
3
stopped at 4
```

## Iterate over a collection with for and in

The loop variable takes the next element on each iteration. This example totals the list items. For weak and embedded elements or for map key-value pairs, see [Collections by Example](Collections-by-Example).

```meo
import std.console { print };
void main() {
    List<int64> s_scores = new List<int64>();
    s_scores.add(7);
    s_scores.add(9);
    s_scores.add(8);

    int64 v_total = 0;
    for (int64 v_score in s_scores) {
        v_total = v_total + v_score;
    }
    print(`total: ${v_total}`);
    print(`average: ${v_total / s_scores.count()}`);
}
```

```text
total: 24
average: 8
```

## Common mistakes

Use `*` and `/` for multiplication and division. A zero integer divisor faults at runtime, and a catch handler does not recover that fault.

## Recommended usage

Guard input before division and use parentheses when grouping would otherwise be unclear.

## Exercises

Modify the list average example to print a fallback for an empty list and a fractional average for a list of 7 and 8.

## Summary

Branches select one path. Loops repeat work. Arithmetic precedence and short-circuit evaluation determine when operands run.
