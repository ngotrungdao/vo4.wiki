# Chapter 29 · Memory Model

[Previous chapter](Chapter-28-Inheritance-Abstraction-and-Polymorphism) · [Course contents](Tutorial) · [Next chapter](Chapter-30-Strong-References)

## Introduction

Managed objects form ownership trees. Observers refer to objects without keeping them alive.

## Syntax

```meo
Nút s_root = new Nút();
Nút w_view = s_root;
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

Parent and child ownership determines the destruction order and which views expire.

## Rules and restrictions

Strong locals and static roots own objects. Embedded children are subordinate owners. Weak links can cross the tree.

## Advanced example

Continue with [the extended examples and rules](Ownership-and-Memory-Safety). Add a weak back-reference from a child to its parent. Draw the ownership tree and show that the new edge adds an observation rather than an owning cycle. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/06_embedded).

## Common mistakes

Treating a weak handle like a permanent raw address ignores expiration and revalidation rules.

## Recommended usage

Trace both owner and observer paths when reading unfamiliar object code.

## Exercises

1. Draw the ownership tree for the example, then predict what expires at each removal.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

The ownership tree defines destruction. Weak links model observation separately.
