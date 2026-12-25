# Chapter 28 · Inheritance, Abstraction, and Polymorphism

[Previous chapter](Chapter-27-Composition) · [Course contents](Tutorial) · [Next chapter](Chapter-29-Memory-Model)

## Introduction

Inheritance shares implementation. Abstract classes and interfaces specify behavior that concrete objects supply.

## Syntax

```text
class Child extends Base implements Speaker { ... }
abstract string speak();
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
interface CóTên {
    string tên();
}

interface CóÂmThanh {
    string âm_thanh();
}

abstract class ĐộngVật implements CóTên, CóÂmThanh {
    protected string v_tên;

    constructor(string v_tên) {
        this.v_tên = v_tên;
    }

    string tên() {
        return this?.v_tên;
    }

    abstract string âm_thanh();
}

class ConChó extends ĐộngVật {
    constructor(string v_tên) {
        super(v_tên);
    }

    override string âm_thanh() {
        return "Gâu!";
    }
}

void main() {
    CóÂmThanh w_âm_thanh;
    {
        ConChó s_chó = new ConChó("Mực");
        CóTên w_tên = s_chó;
        w_âm_thanh = s_chó;
        print(`${w_tên?.tên()} nói ${w_âm_thanh?.âm_thanh()}`);
    }
    print(w_âm_thanh == null);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Mực nói Gâu!
true
```

## Behavior and semantics

The interface views dispatch through the concrete object created by `new`.

## Rules and restrictions

One direct base class is allowed. A concrete class can implement multiple interfaces. Overrides match the base signature and visibility.

## Advanced example

Continue with [the extended examples and rules](Inheritance-and-Interfaces). Call a virtual member through a base view and a required method through an interface view referring to the same derived object. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/13_abstract_interfaces).

## Common mistakes

An abstract class cannot be constructed. Instantiate a concrete subclass that implements its obligations.

## Recommended usage

Use a weak interface view when code needs behavior from unrelated classes.

## Exercises

1. Add another implementation and call both through a weak interface parameter.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Runtime dispatch selects an override or interface implementation on the live object.
