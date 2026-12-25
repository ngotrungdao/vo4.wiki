# Chapter 34 · Passing Objects to Functions

[Previous chapter](Chapter-33-Ownership-in-Collections) · [Course contents](Tutorial) · [Next chapter](Chapter-35-Object-Destruction)

## Introduction

A function can operate on a caller-owned object through a weak parameter.

## Syntax

```meo
void update(Note w_note, int64 v_score) { w_note?.v_score = v_score; }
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

The called function changes the caller’s live object using a weak parameter and can tolerate an absent receiver.

## Rules and restrictions

Class and interface parameters use w_. Results can explicitly use weak Type. A weak parameter can be absent or expire during evaluation.

## Advanced example

Continue with [the extended examples and rules](Functions#value-and-weak-parameters). Return a weak view of a caller-owned object from a function. Continue using the view while the caller's owner remains in scope. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/05_weak_references).

## Common mistakes

Declaring an s_ parameter tries to pass ownership and is rejected.

## Recommended usage

Use a weak parameter when a function needs temporary access to caller-owned state.

## Exercises

1. Write a procedure that updates a caller-owned object and call it again with null.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Object arguments grant access while the object lives and leave ownership with the caller.
