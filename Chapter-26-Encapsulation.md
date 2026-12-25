# Chapter 26 · Encapsulation

[Previous chapter](Chapter-25-Constructors) · [Course contents](Tutorial) · [Next chapter](Chapter-27-Composition)

## Introduction

Visibility controls which code can access a member.

## Syntax

```meo
int64 _v_balance;
protected int64 v_total;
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

The public method is the supported path for changing the private field in the sample.

## Rules and restrictions

The private underscore belongs to the member name. protected allows access in the class and subclasses. Module export uses public on eligible top-level declarations.

## Advanced example

Continue with [the extended examples and rules](Classes#member-access). Expose a protected method for derived classes while keeping the state it reads in a private field. Verify that external calls cannot bypass either visibility rule. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/09_class_methods).

## Common mistakes

Accessing an underscore-prefixed field through an owner from main fails because the field is private.

## Recommended usage

Expose the smallest set of methods needed to maintain field invariants.

## Exercises

1. Hide a field and expose a method that changes it only on valid input.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Visibility rules help a class preserve its own state invariants.
