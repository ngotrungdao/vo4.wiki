# Chapter 15 · Scope and Lifetime

[Previous chapter](Chapter-14-Functions) · [Course contents](Tutorial) · [Next chapter](Chapter-17-Lists)

## Introduction

Scope determines name visibility. An owner’s scope also determines when its object expires.

## Syntax

```meo
{
    Note s_note = new Note();
    w_note = s_note;
}
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
class ConChó {
    int64 v_tuổi;
    ConChó w_bạn;
}

void đặt_tuổi(ConChó w_con_chó, int64 v_tuổi) {
    w_con_chó?.v_tuổi = v_tuổi;
}

int64 đọc_tuổi(ConChó w_con_chó) {
    return w_con_chó?.v_tuổi ?? 0;
}

void main() {
    ConChó w_quan_sát;
    ConChó s_chó_nhà = new ConChó();
    {
        ConChó s_chó_con = new ConChó();
        s_chó_nhà.w_bạn = s_chó_con;
        s_chó_con.w_bạn = s_chó_nhà;
        w_quan_sát = s_chó_con;
        w_quan_sát = w_quan_sát;
        đặt_tuổi(w_quan_sát, 3);
        print(`Tuổi: ${đọc_tuổi(s_chó_nhà.w_bạn)}`);
    }
    print(`Bạn sau khi hết phạm vi: ${s_chó_nhà.w_bạn?.v_tuổi}`);
    print(`Đã hết hạn: ${w_quan_sát == null}`);
    đặt_tuổi(w_quan_sát, 4);
    w_quan_sát = null;
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Tuổi: 3
Bạn sau khi hết phạm vi: null
Đã hết hạn: true
```

## Behavior and semantics

The inner owner expires at the closing brace while the outer weak binding remains available.

## Rules and restrictions

A nested block can create short-lived owners. A weak reference outside it remains a valid observation slot and becomes null when its target dies.

## Advanced example

Continue with [the extended examples and rules](Ownership-and-Memory-Safety). Return a weak view of an object whose strong owner is local to the function. After return, test the view against null. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/05_weak_references).

## Common mistakes

An outer weak alias cannot keep an inner object alive.

## Recommended usage

Declare a local in the smallest scope that uses it.

## Exercises

1. Make an outer observer point to two successive inner objects, and print its state at each boundary.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Name visibility and object lifetime are related through ownership, while weak references can outlive their targets.
