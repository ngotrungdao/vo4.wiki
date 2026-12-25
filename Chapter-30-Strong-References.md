# Chapter 30 · Strong References

[Previous chapter](Chapter-29-Memory-Model) · [Course contents](Tutorial) · [Next chapter](Chapter-31-Weak-References)

## Introduction

A strong binding is the single owner of an object and determines when it is destroyed.

## Syntax

```meo
Note s_note = new Note();
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
class ConChó {
    int64 v_tuổi;
    bool v_đã_tiêm_phòng;
}

int64 tuổi_con_chó() {
    ConChó s_con_chó = new ConChó();
    s_con_chó.v_tuổi = 3;
    return s_con_chó.v_tuổi;
}

void main() {
    ConChó s_chó_nhà = new ConChó();
    print(`Tuổi ban đầu: ${s_chó_nhà.v_tuổi}`);
    {
        ConChó s_chó_con = new ConChó();
        s_chó_con.v_đã_tiêm_phòng = true;
        print(`Đã tiêm phòng: ${s_chó_con.v_đã_tiêm_phòng}`);
    }
    print(`Tuổi: ${tuổi_con_chó()}`);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Tuổi ban đầu: 0
Đã tiêm phòng: true
Tuổi: 3
```

## Behavior and semantics

As the strong binding’s scope ends, the associated object becomes unavailable to its observers.

## Rules and restrictions

Strong locals are initialized by fresh construction, are non-null, and cannot be copied, moved, or reassigned. A class static strong property is the class-level ownership exception: it initializes lazily from fresh construction and is destroyed at isolate shutdown. `new Class.copy(source)` creates a separate owner for an eligible class. It does not move the source.

## Advanced example

Continue with [the extended examples and rules](Ownership-and-Memory-Safety). Use a static strong root to keep a shared registry available across calls. Compare its lifetime with an equivalent local owner. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/04_classes).

## Common mistakes

Assigning new Note() to an existing s_note is rejected.

## Recommended usage

Declare the strong owner in the scope that matches the intended lifetime.

## Exercises

1. Create two owners in nested scopes and observe the lifetime of each independently.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A strong binding models a fixed ownership obligation.
