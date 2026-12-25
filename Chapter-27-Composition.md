# Chapter 27 · Composition

[Previous chapter](Chapter-26-Encapsulation) · [Course contents](Tutorial) · [Next chapter](Chapter-28-Inheritance-Abstraction-and-Polymorphism)

## Introduction

Composition builds objects out of other objects using ownership and observation.

## Syntax

```meo
Node e_child;
s_parent.e_child = new Node();
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
class Nút {
    int64 v_giá_trị;
    Nút e_con;
}

class Nhóm {
    List<embed Nút> e_danh_sách;
}

void main() {
    Nút w_đầu;
    Nút w_còn_lại;
    Nút w_cháu;
    {
        Nhóm s_nhóm = new Nhóm();
        s_nhóm.e_danh_sách = new List<embed Nút>();
        List<embed Nút> w_danh_sách = s_nhóm.e_danh_sách;
        w_danh_sách?.add(new Nút());
        w_danh_sách?.add(new Nút());
        w_đầu = w_danh_sách?.[0];
        w_còn_lại = w_danh_sách?.[1];
        w_đầu?.v_giá_trị = 10;
        w_đầu?.e_con = new Nút();
        w_cháu = w_đầu?.e_con;
        w_còn_lại?.v_giá_trị = 20;
        w_danh_sách?.removeAt(0);
        print(`Phần tử đã xóa: ${w_đầu == null}, nút con: ${w_cháu == null}`);
        print(`Phần tử còn lại: ${w_danh_sách?.[0]?.v_giá_trị}`);
    }
    print(`Sau khi nhóm hết phạm vi: ${w_còn_lại == null}`);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Phần tử đã xóa: true, nút con: true
Phần tử còn lại: 20
Sau khi nhóm hết phạm vi: true
```

## Behavior and semantics

The list owns its embedded elements. Removing or destroying the list releases the corresponding children.

## Rules and restrictions

An embedded child belongs to exactly one owner. Clearing or replacing it destroys it and expires weak observations.

## Advanced example

Continue with [the extended examples and rules](Ownership-and-Memory-Safety). Compose a class with an embedded list of children and a weak field for the currently selected child. Removing that child also expires the selection. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/07_embedded_lists).

## Common mistakes

Assigning an already owned instance into an embedded slot cannot transfer ownership.

## Recommended usage

Use embedded children for objects whose lifetime belongs to the parent.

## Exercises

1. Build a parent with an embedded list and remove a child while a weak variable observes it.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Use embedding for owned parts and weak references for independent links.
