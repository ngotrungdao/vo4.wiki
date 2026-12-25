# Chapter 35 · Object Destruction

[Previous chapter](Chapter-34-Passing-Objects-to-Functions) · [Course contents](Tutorial) · [Next chapter](Chapter-36-Memory-Safety)

## Introduction

The generated runtime releases owned objects when scopes or embedded ownership slots end.

## Syntax

```meo
{ Node s_parent = new Node(); }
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

Destroying the root or replacing a child expires observers before the storage can be reused.

## Rules and restrictions

Destroying a subtree invalidates weak observers and releases its descendants. Failed construction cleans up what was initialized. User-defined managed destructors are unavailable.

## Advanced example

Continue with [the extended examples and rules](Ownership-and-Memory-Safety). Throw from a function that constructed a child locally. Catch the exception in the caller and check that an external weak view has expired. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/06_embedded).

## Common mistakes

Expecting scope exit to preserve a child because a weak view exists misunderstands the lifetime rule.

## Recommended usage

Test normal exits and construction or mutation failures when changing ownership code.

## Exercises

1. Observe a child and grandchild, then destroy the parent and print the two observations.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Cleanup and invalidation follow ownership regardless of how many observers exist.
