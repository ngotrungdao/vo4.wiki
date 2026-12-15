# Chapter 46 · C Interoperability

[Previous chapter](Chapter-40a-Packages) · [Course contents](Tutorial) · [Next chapter](Chapter-47-Native-Compilation)

## Introduction

VO4 can call functions supplied by a C library on supported platform and backend combinations. The external declaration describes the C ABI at the VO4 boundary. The C header and library provide the corresponding declaration and implementation.

## Syntax

```vo4
extern "C" c_int answer();
void main() {
    unsafe {
        print(answer());
    }
}
```

Name the function as exported by C. Use a supported external type such as `c_int` for C `int`. Call the external function inside an `unsafe` block.

## Basic example

Save the VO4 code above as `main.vo4`. Save these C files beside it.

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

From the repository root on Windows, with all three files in `ffi-demo/` and the local x64 TinyCC backend built:

```powershell
$vo4c = (Resolve-Path .\dist\vo4c.exe).Path
$tcc = (Resolve-Path .\dist\tcc\tcc.exe).Path
& $tcc -c -o .\ffi-demo\api.o .\ffi-demo\api.c
& $tcc -ar rcs .\ffi-demo\api.a .\ffi-demo\api.o
& $vo4c --c-header .\ffi-demo\api.h --native-lib .\ffi-demo\api.a .\ffi-demo\main.vo4
& .\ffi-demo\main.exe
```

Expected output: `42`.

## Behavior and semantics

The backend links the separately compiled C archive. VO4 checks supported declarations against the supplied native inputs. Crossing the boundary gives C access according to the chosen parameter type. For example, a native buffer argument can lend bytes for the duration of a synchronous call. The C implementation must honor the declared extent and lifetime.

## Rules and restrictions

- Match the declaration, header, library, and target architecture.
- Treat borrowed pointers and buffers as valid only for their documented lifetime. Native code taking a borrowed resource must leave ownership with VO4.
- Register the release function for an owned `NativeResource`. The release function must follow the documented native contract.
- See [platform support](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/platform-support.md) before using another host, target, or native library format.

## Advanced example

The [native resource example](https://github.com/ngotrungdao/vo4/tree/main/examples/58_native_resource_lifetime) wraps an owned C handle and checks that explicit close and scope cleanup release each owned handle once. The [native package example](https://github.com/ngotrungdao/vo4/tree/main/examples/55_native_package) moves native build inputs into a package manifest.

## Common mistakes

Using a VO4 value type where an external-only C type is required can produce a declaration error. Passing a header cannot supply the function body; compile and link the archive. Passing a pointer with a length larger than its readable or writable extent violates the native contract.

## Recommended usage

Keep the C adapter small. Use explicit widths and bounded buffers at the boundary. Exercise both success and cleanup paths with a backend supported by your target.

## Exercises

1. Add a second C function that accepts a C integer and returns its doubled value for small inputs.
2. Change the VO4 declaration to disagree with the header and inspect the diagnostic, then restore the matching declaration.
3. Build the repository native resource example and compare the active-resource count before and after cleanup.

## Summary

A native call needs a matching ABI declaration, compiled library, supported backend, and explicit unsafe call site. Ownership and bounds contracts continue to apply across the boundary.
