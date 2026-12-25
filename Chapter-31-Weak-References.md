# Chapter 31 · Weak References

[Previous chapter](Chapter-30-Strong-References) · [Course contents](Tutorial) · [Next chapter](Chapter-32-Embedded-Objects)

## Introduction

A weak reference provides access while an object is alive and can become absent.

## Syntax

```meo
import std.console { print };
Note w_note = s_note;
print(w_note?.v_title ?? "expired");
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

A weak write skips the assignment when the target has expired.

## Rules and restrictions

Use ?. even after a null check. Calls and argument evaluation can invalidate a receiver before its final access.

## Advanced example

Continue with [the extended examples and rules](Ownership-and-Memory-Safety). Evaluate a call that removes an embedded child while another expression uses a weak view. Trace the revalidation before the final access. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/05_weak_references).

## Common mistakes

Using w_note.v_title is rejected. A one-time null check does not change the access operator.

## Recommended usage

Use ?. and handle absence at the point of access.

## Exercises

1. Hold a weak observer outside the owner’s block and print before and after cleanup.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Weak references allow shared access without sharing ownership.
