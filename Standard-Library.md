# Standard Library

[Home](Home) · [Imports and Modules](Chapter-40-Imports-and-Modules) · [File I/O](File-IO)

Language types, ownership, tasks, isolates, and channels are used directly. Printing, console I/O, files, processes, networking, text conversion, and native helpers come from standard packages.

## Imports

Use `std.*` in new code. The older `builtin.*` spellings resolve to the same packages.

| Import | Package |
| --- | --- |
| `std.console` | `print`, `write`, `writeError`, `readLine`, and `ConsoleError` |
| `std.filesystem` | File and directory APIs, including `FileError` |
| `std.process` | Arguments, exit status, and child processes |
| `std.net` | Network errors and TCP owners |
| `std.text` | Whole-string UTF-8 encoding and decoding |
| `std.native` | Native conversion errors and streaming UTF-8 |

```meo
import std.console { print };

void main() {
    print(42);
}
```

A qualified import keeps the module name:

```meo
module app;
import std.console as io;

void main() {
    io.print(42);
}
```

Selective, aliased, and plain imports follow the same rules as ordinary modules. Standard imports need no `[dependencies]` entry and no separate package install. The compiler finds `stdlib/` beside `meo`.

## What stays in the language

`List`, `Map`, `Set`, strings, tasks, isolates, channels, `NativeBuffer`, and `NativeResource` do not require a standard import. A program that only computes values still needs `std.console` if it calls `print`.

## Compatibility

Command-line builds accept both `std.console` and `builtin.console`. Both spellings share one provider. New examples in this wiki use `std.*`.

See [Reading and Writing Files](File-IO) for `std.filesystem`, and the [core packages guide](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/core-packages.md) for the current package contracts.
