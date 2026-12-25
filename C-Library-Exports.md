# Exporting a Meo Library to C

[Course contents](Tutorial) · [Calling C from Meo](Chapter-46-C-Interoperability) · [Packages](Chapter-40a-Packages)

[Passing numbers, strings, and records across the C boundary](C-Interop-Data-Types)

This example builds a **C application → Meo DLL → C function**. The host uses the generated C header, and the Meo package links a separately compiled C archive. A library written entirely in Meo uses the same export workflow and omits the native archive.

## Create the library package

Create this layout. The package name and its module directory both use `bridge`.

```text
bridge/
  meo.toml
  src/bridge/main.meo
  native/api.h
  native/api.c
  consumer.c
```

### Manifest

`meo.toml` declares a library and tells the compiler which header and C archive to use. The paths are relative to the manifest.

```toml
[package]
name = "bridge"
kind = "library"

[native]
headers = ["native/api.h"]
libraries = ["native/api.a"]
```

### C implementation

`native/api.h`

```c
#include <stdint.h>
int64_t native_double(int value);
```

`native/api.c`

```c
#include "api.h"

int64_t native_double(int value) {
    return (int64_t)value * 2;
}
```

### Meo import and export

`src/bridge/main.meo`

```meo
module bridge;

extern "C" int64 native_double(c_int v_value);

export "C" int64 answer() {
    unsafe {
        return native_double(21);
    }
}
```

`extern "C"` declares the incoming C function. The external parameter uses `c_int` to match C `int`; the result uses `int64` to match `int64_t`. `unsafe` marks the call into C. The top-level `export "C"` function exposes the outgoing interface. The library package has no `main()`; the host owns the entry point.

## Write a separate C application

Save this as `consumer.c`. It checks the ABI version, creates a context, calls the export, and destroys the context. The function's return code is a `meo_status`; the actual answer is written through the output pointer on `MEO_OK`.

```c
#include "bridge.h"
#include <inttypes.h>
#include <stdio.h>

int main(void) {
    meo_context *ctx = NULL;
    int64_t value = 0;

    if (!meo_abi_compatible(meo_p6_bridge_abi_version(),
                            meo_p6_bridge_ABI_VERSION)) {
        fputs("Incompatible Meo ABI\n", stderr);
        return 1;
    }
    if (meo_p6_bridge_context_create(&ctx) != MEO_OK) {
        fputs("Could not create Meo context\n", stderr);
        return 1;
    }

    meo_status call = meo_p6_bridge_answer(ctx, &value);
    meo_status cleanup = meo_p6_bridge_context_destroy(ctx);
    if (call != MEO_OK || cleanup != MEO_OK) {
        fputs("Meo call or cleanup failed\n", stderr);
        return 1;
    }

    printf("Answer: %" PRId64 "\n", value);
    return 0;
}
```

## Build and run on Windows x64

Start in the Meo source repository with its compiler already built. The commands assume your `bridge` directory is directly below that root.

```powershell
$meo = (Resolve-Path .\dist\meo.exe).Path
$clang = (Resolve-Path .\dist\llvm\bin\clang.exe).Path
$ar = (Resolve-Path .\dist\llvm\bin\llvm-ar.exe).Path
$sysroot = (Resolve-Path .\dist\mingw).Path
$linker = (Resolve-Path .\dist\llvm\bin\ld.lld.exe).Path
$clangArgs = @(
    '--no-default-config'
    '--target=x86_64-w64-windows-gnu'
    "--sysroot=$sysroot"
    "--ld-path=$linker"
    '-rtlib=libgcc'
    '-static'
)

Push-Location .\bridge
try {
    & $clang @clangArgs -c -o .\native\api.o .\native\api.c
    if ($LASTEXITCODE) { throw 'C compilation failed' }

    & $ar rcs .\native\api.a .\native\api.o
    if ($LASTEXITCODE) { throw 'C archive creation failed' }

    $bundle = & $meo build
    if ($LASTEXITCODE) { throw 'Meo library build failed' }

    $dll = Join-Path $bundle 'bridge.dll'
    & $clang @clangArgs -I $bundle .\consumer.c $dll -o .\consumer.exe
    if ($LASTEXITCODE) { throw 'C consumer build failed' }

    Copy-Item -LiteralPath $dll -Destination .
    & .\consumer.exe
    if ($LASTEXITCODE) { throw 'C consumer failed' }
} finally {
    Pop-Location
}
```

Expected output

```text
Answer: 42
```

The build prints a bundle directory containing `bridge.h` and `bridge.dll`. Use the matching header when building the host, and deploy the DLL beside the host executable for this example. The archive is linked into the DLL. If a package links against separate shared providers, deploy those providers too. For Linux and Android shared objects, check the supported target and backend combinations. [Platform support](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/architecture/platform-support.md)

## Use the generated ABI from another host

- Use the generated header for symbol names, types, cleanup functions, and the required ABI version. If the host resolves symbols at runtime, check the library's version function before calling its other exports.
- Treat `meo_context` as opaque. Distinct contexts have independent static state. Coordinate calls sharing a context and destroy it only after all callers are done, before unloading the library.
- Read result slots only on `MEO_OK`. A Meo exception crossing the export boundary arrives as `MEO_EXCEPTION`. Query the error through `last_error` or `last_error_message` before the next accepted export call. After `MEO_FATAL`, destroy the context.
- String inputs are UTF-8 bytes plus an explicit length. Returned strings and buffer results are length-delimited `meo_buffer` values. Release each successful buffer with the same library's `buffer_release`.

The export ABI is experimental. The [C export contract](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#c-library-exports) lists supported signatures, statuses, and ownership rules.

## More complete examples

| Example | What the host does |
| --- | --- |
| [Calculator library](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/93_c_library) | Calls an arithmetic export, passes UTF-8 and byte buffers, releases results, and inspects exception details |
| [Stock library](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/95_stock_library) | Uses independent contexts, handles a range exception, and receives a UTF-8 result, printing `widget: 5` |
| [Android calculator](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/94_android_calculator) | Consumes a Meo shared object through JNI from an Android app |
