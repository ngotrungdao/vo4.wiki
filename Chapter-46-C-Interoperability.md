# Chapter 46 · C Interoperability

[Previous chapter](Chapter-45-Concurrency-Safety) · [Course contents](Tutorial) · [Next chapter](Chapter-47-Native-Compilation)

[Passing numbers, strings, and records across the C boundary](C-Interop-Data-Types)

## Two directions

- **Meo calls C.** Follow this chapter to compile a C adapter and call it from a Meo executable. The [native interop example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/54_native_interop) also demonstrates C strings, buffers, and resource cleanup.
- **Another application calls Meo.** Follow [Exporting a Meo Library to C](C-Library-Exports) for a complete C host calling a Meo DLL that also calls a C function.
## Introduction

Meo can call functions supplied by a C library on supported platform and backend combinations. The external declaration describes the C ABI at the Meo boundary. The C header and library provide the corresponding declaration and implementation.

## Syntax

```meo
import std.console { print };
extern "C" c_int answer();
void main() {
    unsafe {
        print(answer());
    }
}
```

Name the function as exported by C. Use a supported external type such as `c_int` for C `int`. Call the external function inside an `unsafe` block.

## Basic example

Save the Meo code above as `main.meo`. Save these C files beside it.

`api.h`:

```c
int answer(void);
```

`api.c`:

```c
#include "api.h"

int answer(void) {
    return 42;
}
```

From the repository root on Windows, with all three files in `ffi-demo/` and the Clang toolchain built:

```powershell
$meo = (Resolve-Path .\dist\meo.exe).Path
$clang = (Resolve-Path .\dist\llvm\bin\clang.exe).Path
$ar = (Resolve-Path .\dist\llvm\bin\llvm-ar.exe).Path
& $clang --no-default-config --target=x86_64-w64-windows-gnu --sysroot=(Resolve-Path .\dist\mingw) -c -o .\ffi-demo\api.o .\ffi-demo\api.c
& $ar rcs .\ffi-demo\api.a .\ffi-demo\api.o
& $meo --c-header .\ffi-demo\api.h --native-lib .\ffi-demo\api.a .\ffi-demo\main.meo
& .\ffi-demo\main.exe
```

Expected output: `42`.

## Behavior and semantics

The backend links the separately compiled C archive. Meo checks supported declarations against the supplied native inputs. Crossing the boundary gives C access according to the chosen parameter type. For example, a native buffer argument can lend bytes for the duration of a synchronous call. The C implementation must honor the declared extent and lifetime.

## Rules and restrictions

- Match the declaration, header, library, and target architecture.
- Treat borrowed pointers and buffers as valid only for their documented lifetime. Native code taking a borrowed resource must leave ownership with Meo.
- Register the release function for an owned `NativeResource`. The release function must follow the documented native contract.
- See [platform support](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/architecture/platform-support.md) before using another host, target, or native library format.

## Advanced example

The [native resource example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/58_native_resource_lifetime) wraps an owned C handle and checks that explicit close and scope cleanup release each owned handle once. The [native package example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/55_native_package) moves native build inputs into a package manifest.

## Common mistakes

Using a Meo value type where an external-only C type is required can produce a declaration error. Passing a header cannot supply the function body; compile and link the archive. Passing a pointer with a length larger than its readable or writable extent violates the native contract.

## Recommended usage

Keep the C adapter small. Use explicit widths and bounded buffers at the boundary. Exercise both success and cleanup paths with a backend supported by your target.

## Exercises

1. Add a second C function that accepts a C integer and returns its doubled value for small inputs.
2. Change the Meo declaration to disagree with the header and inspect the diagnostic, then restore the matching declaration.
3. Build the repository native resource example and compare the active-resource count before and after cleanup.

## Summary

A native call needs a matching ABI declaration, compiled library, supported backend, and explicit unsafe call site. Ownership and bounds contracts continue to apply across the boundary.
