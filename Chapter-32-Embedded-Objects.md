# Chapter 32 · Embedded Objects

[Previous chapter](Chapter-31-Weak-References) · [Course contents](Tutorial) · [Next chapter](Chapter-33-Ownership-in-Collections)

## Introduction

An embedded slot owns a fresh child or is empty.

## Syntax

```meo
s_root.e_child = new Node();
s_root.e_child = null;
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
class Nút {
    int64 v_giá_trị;
    Nút e_con;
}

void main() {
    Nút w_con;
    Nút w_cháu;
    {
        Nút s_gốc = new Nút();
        print(s_gốc.e_con == null);
        s_gốc.e_con = new Nút();
        s_gốc.e_con?.v_giá_trị = 10;
        s_gốc.e_con?.e_con = new Nút();
        s_gốc.e_con?.e_con?.v_giá_trị = 20;
        w_con = s_gốc.e_con;
        w_cháu = w_con?.e_con;
        print(`Con: ${w_con?.v_giá_trị}, cháu: ${w_cháu?.v_giá_trị}`);

        s_gốc.e_con = new Nút();
        print(`Sau khi thay con: ${w_con?.v_giá_trị}, ${w_cháu?.v_giá_trị}`);
        w_con = s_gốc.e_con;
        s_gốc.e_con = null;
        print(`Sau khi xóa con: ${w_con == null}`);

        s_gốc.e_con = new Nút();
        w_con = s_gốc.e_con;
    }
    print(`Sau khi gốc hết phạm vi: ${w_con == null}`);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
true
Con: 10, cháu: 20
Sau khi thay con: null, null
Sau khi xóa con: true
Sau khi gốc hết phạm vi: true
```

## Behavior and semantics

Clearing the field invalidates all weak observers of its prior object.

## Rules and restrictions

Construct directly in the slot. Replacement is staged and the previous child is released on successful commit. Embedded access uses `?.`.

## Advanced example

Continue with [the extended examples and rules](Ownership-and-Memory-Safety). Make the replacement constructor throw a catchable exception. After the catch, check whether the earlier embedded child stayed installed. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/06_embedded).

## Common mistakes

Adopting another owner’s object or returning an embedded child as an owner is rejected.

## Recommended usage

Construct replacement children directly under the destination owner.

## Exercises

1. Observe a child, replace it, and compare that observation with one of the new child.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Embedding composes ownership and gives deterministic child destruction.
