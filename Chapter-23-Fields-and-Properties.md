# Chapter 23 · Fields and Properties

[Previous chapter](Chapter-22-Classes-and-Objects) · [Course contents](Tutorial) · [Next chapter](Chapter-24-Methods)

## Introduction

Fields store per-instance state. Static fields belong to a class.

## Syntax

```meo
int64 v_value;
Node w_peer;
Node e_child;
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

An embedded field becomes present after construction and absent after removal. Existing weak views expire.

## Rules and restrictions

Value fields hold values, weak fields observe, and embedded fields own. Instance object fields use `w_` or `e_`. A strong instance field is rejected. A static strong field is the class-level ownership exception and must start from fresh construction.

## Advanced example

Continue with [the extended examples and rules](Classes#fields-and-methods). Add a static strong collection field and an embedded field to the same class. Trace which one is tied to the class and which is tied to the instance. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/06_embedded).

## Common mistakes

A strong instance field is rejected. Use an embedded field for owned children.

## Recommended usage

Use the field prefix to make lifetime expectations explicit.

## Exercises

1. Add a weak link between two nodes and then replace an embedded child.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A field’s prefix determines the lifetime role of its stored value or reference.
