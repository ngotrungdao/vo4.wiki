# Chapter 22 · Classes and Objects

[Previous chapter](Chapter-21-Structs) · [Course contents](Tutorial) · [Next chapter](Chapter-23-Fields-and-Properties)

## Introduction

A class defines state and behavior for a managed object with identity.

## Syntax

```vo4
ClassName s_instance = new ClassName();
```

## Basic example

Save this complete program as `lesson.vo4` in your working directory.

```vo4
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
& .\dist\vo4c.exe .\lesson.vo4
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Tuổi ban đầu: 0
Đã tiêm phòng: true
Tuổi: 3
```

## Behavior and semantics

A strong receiver reaches its own object state. A weak receiver can view that state while the owner lives.

## Rules and restrictions

A strong local owns a fresh instance. Assign it to a weak variable to observe it. Two calls to new create two objects.

## Advanced example

Continue with [the extended examples and rules](Classes). Take a weak view of one of two strong-owned instances. Update that instance through a method and read the changed value from the view. The course's basic program uses the [repository example](https://github.com/ngotrungdao/vo4/tree/main/examples/04_classes).

## Common mistakes

Expecting assignment to copy an object's fields confuses identity with struct value semantics.

## Recommended usage

Construct each independent object directly in its owner.

## Exercises

1. Construct two instances and verify changing one leaves the other intact.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A class declaration defines a type. Construction creates an owned instance.
