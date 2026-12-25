# Chapter 37 · Closures and Callbacks

[Previous chapter](Chapter-36-Memory-Safety) · [Course contents](Tutorial) · [Next chapter](Chapter-38-Generics)

## Introduction

A callable value packages a function signature and, in a closure, captured state.

## Syntax

```meo
alias Formatter = string Function(string);
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
alias Transform<T : value> = T Function(T);

int64 increment(int64 v_value) {
    return v_value + 1;
}

int64 apply(Transform<int64> v_transform, int64 v_value) {
    return v_transform(v_value) ?? -1;
}

weak T observe<T : object>(T w_value) {
    return w_value;
}

class Labels {
    static string apply(Transform<string> v_transform, string v_value) {
        return v_transform(v_value) ?? "unavailable";
    }
}

class Menu {
    string v_prefix;

    constructor(string v_prefix) { this.v_prefix = v_prefix; }

    string format(string v_name) {
        return `${this?.v_prefix ?? ""}${v_name}`;
    }
}

void main() {
    print(apply(increment, 41));

    int64 v_factor = 3;
    Transform<int64> s_multiply = (int64 v_value) {
        return v_value * v_factor;
    };
    v_factor = 10;
    print(apply(s_multiply, 7));

    string v_prefix = "Order: ";
    Transform<string> s_label = (string v_value) {
        return `${v_prefix}${v_value}`;
    };
    print(Labels.apply(s_label, "tea"));

    Transform<string> s_order = (string v_name) {
        Transform<string> s_decorate = (string v_status) {
            return `${v_prefix}${v_name} ${v_status}`;
        };
        return s_decorate("ready");
    };
    print(s_order("tea"));

    Transform<string> v_formatter;
    Menu w_observed;
    {
        Menu s_menu = new Menu("Menu: ");
        v_formatter = s_menu.format;
        w_observed = observe(s_menu);
        print(Labels.apply(v_formatter, "coffee"));
        print(w_observed?.format("tea") ?? "unavailable");
    }
    print(Labels.apply(v_formatter, "tea"));
    print(w_observed == null);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
42
21
Order: tea
Order: tea ready
Menu: coffee
Menu: tea
unavailable
true
```

## Behavior and semantics

A closure can carry a value copied at capture time. A bound receiver remains weak and can expire.

## Rules and restrictions

Closures can copy permitted value captures. Bound instance callbacks observe the receiver weakly. Callable signatures describe the arguments and result.

## Advanced example

Continue with [the extended examples and rules](Advanced-Language-Features#closures-and-callbacks). Bind a method to a callable, leave its owner's scope, and handle the nullable result when invoking the stored callable. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/52_callbacks).

## Common mistakes

A bound method kept in a variable does not keep the instance alive.

## Recommended usage

Identify which captures should be value copies and which access depends on live objects.

## Exercises

1. Create a formatter from a closure and show the captured value after changing the original local.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Callable values can retain captured values and weakly observe instances.
