# Developer Commands

[Home](Home) · [Packages](Chapter-40a-Packages) · [Testing and Debugging](Chapter-48-Testing-and-Debugging)

These commands are the current `meo` project workflow. Raw compilation of `.meo` files remains available.

## Create a CLI project

```powershell
& .\dist\meo.exe create cli hello_cli
```

`create cli <name>` creates a new directory. The name must be a valid module name. The project contains `meo.toml`, `src/<name>/main.meo`, a short README, and `.gitignore`. The generated program imports `std.console` and `std.process`, prints `Hello, <argument>!`, and uses `world` when no argument is given.

## Run a project

From the project directory:

```powershell
& ..\dist\meo.exe run -- Ada
```

`run` finds the nearest `meo.toml`, builds the application, and runs it. Arguments after `--` are passed to the program. A successful run returns the program's exit status. `run` requires an application package.

## Build

```powershell
& .\dist\meo.exe build
& .\dist\meo.exe build --debug
```

`build` writes the normal package output. `build --debug` uses a debug profile and a separate `build/debug/` artifact. Debug builds emit debug maps and `#line` mappings.

## Debug

```powershell
& .\dist\meo.exe debug --dap
```

`meo debug` without `--dap` prints `usage: meo debug --dap [-- program arguments...]` and exits with status 2. `meo debug --dap` requires an application package. The current status guide describes that command as a Debug Adapter Protocol session for the built program.

## Check

```powershell
& .\dist\meo.exe check
```

`meo check` is recognized and refused. The compiler prints `this developer command is not implemented in this slice` and exits with status 2. A reusable check-only analysis API exists inside the compiler. The command-line check is not available. No language server is included yet.

## Other commands

```text
meo source.meo [more.meo ...]
meo --emit-c source.meo [more.meo ...] [output.c]
meo update [dependency.path]
```

`update` refreshes a local dependency lockfile. Git dependencies are not supported. A targeted `meo update` path is rejected with `targeted dependency updates are not yet supported`.
