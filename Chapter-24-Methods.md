# Chapter 24 · Methods

[Previous chapter](Chapter-23-Fields-and-Properties) · [Course contents](Tutorial) · [Next chapter](Chapter-25-Constructors)

## Introduction

A method associates behavior with a class or instance. A static method belongs to the class.

## Syntax

```text
int64 count() { ... }
static int64 reads() { ... }
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
class ConChó {
    int64 _v_tuổi;

    void đặt_tuổi(int64 v_tuổi_mới) {
        this?._v_tuổi = v_tuổi_mới;
    }

    int64 tuổi() {
        return this?._v_tuổi ?? 0;
    }
}

void main() {
    ConChó w_chó;
    {
        ConChó s_chó = new ConChó();
        s_chó.đặt_tuổi(3);
        w_chó = s_chó;
        w_chó?.đặt_tuổi(4);
        print(`Tuổi: ${w_chó?.tuổi()}`);
    }
    print(`Sau khi hết phạm vi: ${w_chó?.tuổi()}`);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Tuổi: 4
Sau khi hết phạm vi: null
```

## Behavior and semantics

The bound receiver is checked before weak dispatch. The method can update a live object through its weak `this`.

## Rules and restrictions

Call a strong receiver through a dot and a weak or embedded one through `?.`. Ordinary instance this is weak.

## Advanced example

Continue with [the extended examples and rules](Classes). Take a bound instance method as a callable, then call it before and after the owner exits. Compare with a static method that has no object receiver. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/09_class_methods).

## Common mistakes

Using this.field in an ordinary instance method is rejected. Use this?.field.

## Recommended usage

Use an instance method for behavior tied to an object and a static method for class-level behavior.

## Exercises

1. Add a method that changes a field and a static method that returns a class-wide count.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Receiver access and visibility rules apply even when methods use ordinary function syntax.
