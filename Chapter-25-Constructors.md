# Chapter 25 · Constructors

[Previous chapter](Chapter-24-Methods) · [Course contents](Tutorial) · [Next chapter](Chapter-26-Encapsulation)

## Introduction

Construction initializes an instance before it is exposed to callers.

## Syntax

```meo
constructor(string v_name) { this._v_name = v_name; }
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
class ConChó {
    string _v_tên;
    int64 _v_tuổi;

    constructor(string v_tên, int64 v_tuổi) {
        this._v_tên = v_tên;
        this._v_tuổi = v_tuổi;
    }

    string mô_tả() {
        return `${this?._v_tên}, ${this?._v_tuổi} tuổi`;
    }
}

class Nhà {
    ConChó e_chó;
}

void main() {
    ConChó s_chó = new ConChó("Mực", 3);
    print(s_chó.mô_tả());

    Nhà s_nhà = new Nhà();
    s_nhà.e_chó = new ConChó("Vàng", 2);
    print(s_nhà.e_chó?.mô_tả());

    List<embed ConChó> s_đàn = new List<embed ConChó>();
    s_đàn.add(new ConChó("Đốm", 1));
    print(s_đàn[0]?.mô_tả());
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Mực, 3 tuổi
Vàng, 2 tuổi
Đốm, 1 tuổi
```

## Behavior and semantics

The constructor initializes each object before the owner or collection presents it to other code.

## Rules and restrictions

A class can declare one constructor. Its fields have defaults before its body. A constructor has restricted this access; a base constructor runs first.

## Advanced example

Continue with [the extended examples and rules](Classes#constructors-and-the-receiver). Add a derived constructor with an explicit `super(...)` call and initialize the derived fields after it. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/10_constructors).

## Common mistakes

Calling an ordinary instance method on constructor this is rejected.

## Recommended usage

Put required initialization in the constructor.

## Exercises

1. Add an initialization parameter and fix each affected construction site.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Use constructors to establish state and construct objects directly in their owner.
