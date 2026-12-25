# Passing Numbers, Strings, and Records Across the C Boundary

[Calling C from Meo](Chapter-46-C-Interoperability) · [Exporting a Meo library](C-Library-Exports)

The invoice example passes integers, floats, a Boolean, and UTF-8 text from a C host to a Meo DLL. The DLL calls a C adapter that reconstructs an `InvoiceLine` struct and passes it by value to a C function. The host receives a UTF-8 receipt.

## Which types can cross?

| Data | C calls a Meo export | Meo calls C |
| --- | --- | --- |
| Whole numbers | `int64` maps to `int64_t` | `int64` maps to `int64_t`; external `c_int` and `c_size_t` map to C `int` and `size_t` with checked conversions |
| Floating point | `float32` and `float64` map to `float` and `double` | Same scalar mappings |
| Boolean | Export `bool` uses `meo_bool`, which is C `_Bool` | Imported `bool` parameters and results map to C `_Bool` |
| UTF-8 string | Input is pointer plus byte length. Output is a library-owned `meo_buffer` | `cstring` passes temporary NUL-terminated UTF-8. Use a bounded buffer or the [owned native-string API](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#owned-native-strings) for text returned by C |
| Struct or record | A non-null, non-empty, unmanaged Meo struct can cross by value when every field is an allowed scalar, enum, flags, or nested supported struct | Meo calls C through an adapter when the C side needs a C struct. The generated header is authoritative for exported struct layout |

The generated header names exported struct types and checks size, alignment, and field offsets against the compiler used to build the library. Those checks do not certify mixed calling conventions between unrelated toolchains. Nullable scalars, callbacks, and generics stay outside the export contract.

## Complete example

Create a directory called `invoice-demo` under your Meo repository root. Add these five files.

### `meo.toml`

```toml
[package]
name = "invoice"
kind = "library"

[native]
headers = ["native/invoice.h"]
libraries = ["native/invoice.a"]
```

### `native/invoice.h`

```c
#include <stddef.h>
#include <stdint.h>

int64_t invoice_total(int64_t quantity, int64_t cents, float tax, double discount);
size_t invoice_label_bytes(const char *label);
```

### `native/invoice.c`

```c
#include "invoice.h"
#include <string.h>

typedef struct {
    int64_t quantity;
    int64_t unit_cents;
    float tax;
    double discount;
} InvoiceLine;

static int64_t total_line(InvoiceLine line) {
    double subtotal = (double)line.quantity * (double)line.unit_cents;
    return (int64_t)(subtotal * (1.0 + (double)line.tax) - line.discount);
}

int64_t invoice_total(int64_t quantity, int64_t cents, float tax, double discount) {
    InvoiceLine line = { quantity, cents, tax, discount };
    return total_line(line);
}

size_t invoice_label_bytes(const char *label) {
    return strlen(label);
}
```

### `src/invoice/main.meo`

```meo
module invoice;

exception InvalidInvoice {}

extern "C" int64 invoice_total(int64 v_quantity, int64 v_cents,
                               float32 v_tax, float64 v_discount);
extern "C" c_size_t invoice_label_bytes(cstring v_label);

export "C" string receipt(string v_label, int64 v_quantity, int64 v_cents,
                          float32 v_tax, float64 v_discount, bool v_taxable) {
    if (v_quantity < 0 || v_quantity > 10000 || v_cents < 0 ||
        v_cents > 100000 || (v_tax >= 0.0 && v_tax <= 1.0) == false ||
        (v_discount >= 0.0 && v_discount <= 100000.0) == false) {
        throw InvalidInvoice();
    }

    float32 v_applied_tax = 0.0;
    if (v_taxable) { v_applied_tax = v_tax; }

    unsafe {
        int64 v_total = invoice_total(v_quantity, v_cents, v_applied_tax, v_discount);
        int64 v_size = invoice_label_bytes(v_label);
        return `${v_label}: ${v_total} cents (${v_size} UTF-8 bytes)`;
    }
}
```

### `consumer.c`

```c
#include "invoice.h"
#include <stdio.h>

int main(void) {
    static const unsigned char label[] = { 'c', 'a', 'f', 0xc3, 0xa9 };
    meo_context *ctx = NULL;
    meo_buffer receipt = {0};
    int result = 1;

    if (!meo_abi_compatible(meo_p7_invoice_abi_version(),
                            meo_p7_invoice_ABI_VERSION) ||
        meo_p7_invoice_context_create(&ctx) != MEO_OK) {
        fputs("Could not start the Meo library\n", stderr);
        return 1;
    }

    if (meo_p7_invoice_receipt(ctx, label, sizeof(label), 2, 500,
                               0.25f, 50.0, 1, &receipt) == MEO_OK &&
        fwrite(receipt.data, 1, receipt.length, stdout) == receipt.length &&
        fputc('\n', stdout) != EOF) {
        result = 0;
    }

    if (meo_p7_invoice_buffer_release(&receipt) != MEO_OK)
        result = 1;
    if (meo_p7_invoice_context_destroy(ctx) != MEO_OK)
        result = 1;
    return result;
}
```

## Build and run on Windows x64

Run this in PowerShell from the Meo source repository root after building the compiler.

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

Push-Location .\invoice-demo
try {
    & $clang @clangArgs -c -o native/invoice.o native/invoice.c
    if ($LASTEXITCODE) { throw 'C compilation failed' }

    & $ar rcs native/invoice.a native/invoice.o
    if ($LASTEXITCODE) { throw 'C archive creation failed' }

    $bundle = & $meo build
    if ($LASTEXITCODE) { throw 'Meo library build failed' }

    $dll = Join-Path $bundle 'invoice.dll'
    & $clang @clangArgs -I $bundle consumer.c $dll -o consumer.exe
    if ($LASTEXITCODE) { throw 'Consumer build failed' }

    Copy-Item -LiteralPath $dll -Destination .
    & .\consumer.exe
    if ($LASTEXITCODE) { throw 'Consumer run failed' }
} finally {
    Pop-Location
}
```

Expected UTF-8 output

```text
café: 1200 cents (5 UTF-8 bytes)
```

The C host supplies the five UTF-8 bytes of `café` without a terminator. The generated export wrapper passes a Meo string to `receipt`. The `cstring` adapter then supplies a temporary NUL terminator when calling `invoice_label_bytes`. The example expects a label with no embedded NUL. The export string ABI can accept embedded NUL, but converting such a label to `cstring` raises a fatal error. Use pointer-and-length buffer APIs when your payload can contain zero bytes. The C host writes the receipt using its returned byte length and releases it with the DLL's `buffer_release`.

The arithmetic is deliberately simple: two items at 500 cents, 25% tax, and a 50-cent discount. The example truncates any fractional cent. A production invoicing API needs an explicit rounding policy.

## Practice

1. Pass 0 as the Boolean argument. Confirm that the total becomes 950 cents.
2. Pass a negative quantity. Inspect `MEO_EXCEPTION` and retrieve the error message before making another export call.
3. Add a new field to `InvoiceLine` and expose it through a scalar parameter. Rebuild the DLL and use its newly generated header in the C host.

See the [C import contract](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#initial-c-interoperability-milestone) and [C export contract](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#c-library-exports) for full ABI rules.
