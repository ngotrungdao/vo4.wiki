# Reading and Writing Files

[Course contents](Tutorial) · [Imports and Modules](Chapter-40-Imports-and-Modules) · [Exceptions and Error Handling](Chapter-39-Error-Handling)

## Introduction

Import `std.filesystem` to read and write files synchronously. The older `builtin.filesystem` spelling still resolves to the same package. Use the text API for ASCII or UTF-8 and the binary API when every byte must be preserved, such as in an image, archive, or legacy-encoded file.

## Syntax

| Operation | Call | Result |
| --- | --- | --- |
| Read text | `fs.readText(path)` | A string decoded as UTF-8 |
| Write text | `fs.writeText(path, text)` | Creates or replaces the file with the exact UTF-8 bytes of the string |
| Create a binary file | `fs.createFile(path)` | Creates a new empty file and fails if the path already exists |
| Write binary | `fs.writeAt(path, buffer, length, offset)` | Number of bytes written |
| Read binary | `fs.readAt(path, buffer, offset)` | Number of bytes read, up to the buffer capacity |

## Basic examples

Save one example at a time as `file-lesson/demo/main.meo` starting from your repository root. The directory `demo` matches `module demo;`. Replace `main.meo` between examples instead of adding multiple files with separate `main` functions to the same module. Compile from the repository root, then run from the lesson directory so the relative output paths resolve there.

```powershell
& .\dist\meo.exe .\file-lesson\demo\main.meo
if ($LASTEXITCODE -eq 0) {
    Push-Location .\file-lesson
    try { & .\demo\main.exe } finally { Pop-Location }
}
```

### ASCII text

This uses only ASCII characters. ASCII bytes are also valid UTF-8, so the same text API handles both.

```meo
module demo;

import std.console { print };
import std.filesystem as fs;

void main() {
    try {
        fs.writeText("ascii-example.txt", "Hello, Meo!");
        string v_text = fs.readText("ascii-example.txt");
        print(v_text);
    } catch (fs.FileError v_error) {
        print(v_error.v_operation);
        print(v_error.v_code);
    }
}
```

Expected output

```text
Hello, Meo!
```

### UTF-8 text

Vietnamese accents and Japanese characters are written as UTF-8. Byte length and code-point count measure different things.

```meo
module demo;

import std.console { print };
import std.filesystem as fs;

void main() {
    try {
        fs.writeText("utf8-example.txt", "Chào Bình · こんにちは");
        string v_text = fs.readText("utf8-example.txt");
        print(v_text);
        print(v_text.byteLength());
        print(v_text.codePointCount());
    } catch (fs.FileError v_error) {
        print(v_error.v_operation);
        print(v_error.v_code);
    }
}
```

Expected output

```text
Chào Bình · こんにちは
30
17
```

### Binary bytes

Use a fresh binary filename. This example writes four bytes, including zero and values that are not valid standalone UTF-8 bytes.

```meo
module demo;

import std.console { print };
import std.filesystem as fs;

void main() {
    try {
        string v_path = "binary-example.bin";
        NativeBuffer s_bytes = new NativeBuffer(4);
        s_bytes[0] = 0;
        s_bytes[1] = 255;
        s_bytes[2] = 65;
        s_bytes[3] = 128;

        fs.createFile(v_path);
        int64 v_written = fs.writeAt(v_path, s_bytes, 4, 0);
        print(v_written);
        if (v_written != 4) {
            print("Short write");
            return;
        }

        NativeBuffer s_read = new NativeBuffer(4);
        int64 v_read = fs.readAt(v_path, s_read, 0);
        print(v_read);
        int64 v_index = 0;
        while (v_index < v_read) {
            print(s_read[v_index]);
            v_index = v_index + 1;
        }
        if (v_read != 4) {
            print("Short read");
        }
    } catch (fs.FileError v_error) {
        print(v_error.v_operation);
        print(v_error.v_code);
    }
}
```

Expected output

```text
4
4
0
255
65
128
```

## Behavior and semantics

`writeText` writes the supplied string without inserting a newline. Include `\n` in the string if you want a line break in the file. `readText` validates UTF-8. ASCII-only text uses one byte per character in the ASCII range. Non-ASCII UTF-8 code points can take multiple bytes.

Binary offsets and lengths count bytes from zero. `readAt` fills the buffer from its first slot, starting at the given offset in the file. A positive-capacity read at EOF returns zero. Use the returned count to decide which buffer slots contain data from this read.

## Rules and restrictions

- Text writes can replace an existing file. Use the example filenames in a scratch directory.
- `writeAt` requires an existing file, writes starting at the specified offset, and leaves bytes outside the written range intact. It does not truncate an existing file.
- Use a strong local `NativeBuffer` for binary I/O. The write length must fit its capacity and offsets must be nonnegative. Check the byte counts before assuming all requested bytes were transferred.
- Filesystem failures can be handled with `catch (fs.FileError v_error)`. The examples report the operation and error code.

## Advanced example

Use `fs.saveText(path, text)` when replacing a text file through a staged temporary file and rename. Use `fs.readText(path, maxBytes)` when input size must stay bounded. See the [staged text save example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/87_filesystem_save_text) and the [filesystem contract](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#built-in-filesystem).

## Common mistakes

Reading arbitrary bytes with `readText` can fail UTF-8 validation. Counting text code points cannot tell you how many bytes to pass to a binary operation. Rerunning the binary program with its output file still present reports a create error. Choose a fresh filename to repeat that example.

## Exercises

1. Write two lines of ASCII text with an explicit newline, then read them back.
2. Add a character from another script to the UTF-8 example and compare the byte count with the code-point count.
3. Read the binary file starting at byte offset 2 and verify that only `65` and `128` are returned.

## Summary

Use `readText` and `writeText` for both ASCII-only and UTF-8 text. Use `NativeBuffer` with `readAt` and `writeAt` for exact bytes.
