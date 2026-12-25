# Native Interoperability and Development

[Tutorial](Tutorial) · [Ownership and Memory Safety](Ownership-and-Memory-Safety)

## Call a C library

A Meo source file can declare supported C functions with `extern "C"` and supply the matching header and compiled native library at build time. Native calls use `unsafe`. Match the external declaration to the C ABI, including parameter types, the result type, and buffer bounds. Platform support and available library formats depend on the backend.

Use the [native interop example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/54_native_interop) as a lab. Build its C adapter using the repository instructions, then use `--c-header` and `--native-lib` when compiling its Meo source. The [native interop contract](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#initial-c-interoperability-milestone) describes supported external types and lifetime rules.

An owned native resource releases its handle through its registered release function. A borrowed call uses the open handle for the duration of the call. Use the [resource lifetime example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/58_native_resource_lifetime) to trace scope cleanup and explicit close.

## Compilation pipeline

Meo reads source, parses declarations and expressions, checks language rules, and emits C with the required runtime fragments. The executable build sends the generated C to the selected backend. From the Windows repository root, emit C alone with:

```powershell
& .\dist\meo.exe --emit-c .\examples\01_hello\main.meo .\hello-generated.c
```

See the [compiler architecture](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/architecture/compiler.md) and [platform support](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/architecture/platform-support.md).

## Testing and debugging

1. Compile the shortest program that demonstrates the behavior. Read the source location and the first compiler diagnostic.
2. If compilation succeeds, compare the program's output and exit status with the expected result.
3. Exercise an error path, such as input rejected by a function or an expired weak reference. For compiler work, run the regression harness and use its focused runtime cases to reproduce a failure.
4. When checking cleanup behavior on Windows, use the allocation probe and optional AddressSanitizer workflow described in [Ownership and Memory Safety](Ownership-and-Memory-Safety#checking-the-compiler-and-runtime).
5. For an application package, `meo run` builds and starts the program. `meo debug --dap` is the debug entry. `meo check` is recognized and not implemented. See [Developer commands](Developer-Commands).

## Performance

Copying a struct with strings can allocate. A weak observer shares access to an existing object and has tracking costs. Keep these costs in mind when choosing between a struct and a class. When a list's approximate size is known, `reserve(size)` can avoid some growth allocations without changing its count. Measure an actual workload before changing its representation.

## Practice

Emit C for the ownership example and locate both the weak target lookup and the cleanup work on scope exit. Then compile and run the original Meo example to compare its observed output.
