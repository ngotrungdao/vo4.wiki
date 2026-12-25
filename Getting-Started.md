# Getting Started

[Tutorial](Tutorial) · [Home](Home) · [Language Reference](Language-Reference)

Meo is an experimental language for learning and building small compiled programs. Source code compiles to C, and managed objects use deterministic ownership. The examples below introduce the compiler, basic syntax, and the building blocks used throughout the course.

## 1. Build the compiler on Windows

From the [Meo source repository](https://github.com/ngotrungdao/meo), place an LLVM/Clang/LLD bundle and a MinGW-w64 sysroot under `dist\`. The Windows layout expects `dist\llvm\bin\clang.exe`, `dist\llvm\bin\ld.lld.exe`, `dist\llvm\lib\`, `dist\mingw\include`, and `dist\mingw\lib`. The build script requires Python 3.8 or newer. Run it from the repository root in PowerShell.

```powershell
python .\scripts\build.py
```

The build puts `meo.exe` beside `stdlib\`, `llvm\`, and `mingw\` under `dist\`. Keep the standard library and toolchain with the compiler. For Linux commands and platform limitations, see the [platform support notes](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/architecture/platform-support.md) and the [installation guide](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/guides/installation.md).

## 2. Write and run a program

Save this as `hello.meo` in the repository root using UTF-8.

```meo
import std.console { print };
void main() {
    string v_name = "Bình";
    print(`Chào ${v_name}!`);
}
```

```powershell
& .\dist\meo.exe .\hello.meo
if ($LASTEXITCODE -eq 0) { & .\hello.exe }
```

The program prints `Chào Bình!`. Execution starts at `void main()`. Local value names use the `v_` prefix. Backtick strings evaluate expressions inside `${...}`. `print` comes from `std.console` and writes a line. A file that calls `print` imports it with `import std.console { print };`.

## Book checkout at the library

Save the following program as `hello-en.meo` in the repository root. The library lends three books and their checkout period is 14 days. Use UTF-8 encoding.

```meo
import std.console { print };
void main() {
    string v_josé_martí_library = "José Martí Library";
    int64 v_books = 3;
    int64 v_days = 14;
    print(`Library: ${v_josé_martí_library}`);
    print(`Books: ${v_books} · Days: ${v_days}`);
}
```

### Build and run

```powershell
& .\dist\meo.exe .\hello-en.meo
if ($LASTEXITCODE -eq 0) { & .\hello-en.exe }
```

### Expected output

```text
Library: José Martí Library
Books: 3 · Days: 14
```

The program starts at `void main()`. The `v_` prefix marks a value variable. Text after the prefix can contain UTF-8 letters, as in `v_café_name`. Backticks enclose a string template, and `${...}` inserts a value into that template.

### Try it

Change the book count or the number of days, rebuild, and check both lines.

## 3. Add a function and a loop

Replace the contents of `hello.meo` with the following and rerun the same commands.

```meo
import std.console { print };
int64 area(int64 v_width, int64 v_height) {
    return v_width * v_height;
}

void main() {
    int64 v_width = 2;
    while (v_width <= 4) {
        int64 v_area = area(v_width, 3);
        if (v_area >= 9) {
            print(`width ${v_width}: area ${v_area}`);
        }
        v_width = v_width + 1;
    }
}
```

```text
width 3: area 9
width 4: area 12
```

A declaration puts the type before the name. Meo uses `*` for multiplication, `/` for division, and `%` for remainder. Integer overflow, underflow, and division by zero raise an uncatchable arithmetic fault.

## 4. Collect and look up values

```meo
import std.console { print };
void main() {
    List<string> s_names = new List<string>();
    s_names.add("Bình");
    s_names.add("An");
    print(s_names.join(", "));

    Map<string, int64> s_scores = new Map<string, int64>();
    s_scores["Bình"] = 8;
    for (string v_name in s_names) {
        print(`${v_name}: ${s_scores[v_name] ?? 0}`);
    }
}
```

```text
Bình, An
Bình: 8
An: 0
```

Lists preserve element order and use zero-based indexes. A value map lookup can yield `null` when the key is absent. The `??` operator supplies a fallback, so the program prints zero for An.

## 5. Observe an object without owning it

```meo
import std.console { print };
class Note {
    string v_title;

    constructor(string v_title) {
        this.v_title = v_title;
    }
}

void main() {
    Note w_note;
    {
        Note s_note = new Note("Learn Meo");
        w_note = s_note;
        print(w_note?.v_title ?? "expired");
    }
    print(w_note?.v_title ?? "expired");
}
```

```text
Learn Meo
expired
```

`s_note` owns the object until the inner block exits. `w_note` observes it without extending its lifetime. Use `?.` to access a weak reference. The access yields `null` once the object is gone.

## 6. Split a program into modules

Create the following two files under `demo\`. Each module directory sits beside the other.

```text
demo/
  app/main.meo
  geometry/rectangle.meo
```

In `demo/app/main.meo`, import the module and call its exported function.

```meo
module app;

import std.console { print };
import geometry;

void main() {
    print(geometry.area(6, 7));
}
```

In `demo/geometry/rectangle.meo`, mark the function `public` so the application can call it.

```meo
module geometry;

public int64 area(int64 v_width, int64 v_height) {
    return v_width * v_height;
}
```

```powershell
& .\dist\meo.exe .\demo\app\main.meo
if ($LASTEXITCODE -eq 0) { & .\demo\app\main.exe }
```

The program prints `42`. See the [Language Reference](Language-Reference) for import aliases, selective imports, and collection methods.

## Program structure and basic syntax

The compiler looks for a parameterless `void main()` when producing an executable. Braces group statements into blocks, and a semicolon ends a simple statement such as a declaration, assignment, or call. An expression computes a value. For example, `area(v_width, 3)` computes a result, and `print(area(v_width, 3));` uses that result in a statement.

Use `//` for a line comment and `/* ... */` for a block comment. Write source as UTF-8. See [Variables and Types](Variables-and-Types) for identifier rules and prefixes.

## Practice

Modify the first program to print a greeting twice using a function. Then split the function into a helper source file or a separate module and compile again.

## Language guide

- [Variables and Types](Variables-and-Types) explains declarations, built-in types, defaults, scope, and ownership prefixes.
- [Functions](Functions) covers parameters, return values, overloads, recursion, generics, and callable values.
- [Classes](Classes) describes fields, constructors, instance and static members, and visibility.
- [Inheritance and Interfaces](Inheritance-and-Interfaces) covers base construction, virtual dispatch, abstract classes, interfaces, and casts.

## Continue with worked examples

- [Variables and Functions](Variables-and-Functions) shows Japanese, English, and Vietnamese names, plus positional calls, overloads, named arguments, and recursion.
- [Control Flow and Operators](Control-Flow-and-Operators) covers arithmetic, precedence, conditions, and loops.
- [Collections by Example](Collections-by-Example) runs through every List, Map, and Set method, including weak and embedded entries.
- [Classes, Inheritance, and Interfaces](Object-Oriented-Programming) shows constructors, dispatch, abstract classes, and interface parameters.
