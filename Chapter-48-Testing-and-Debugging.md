# Chapter 48 · Testing and Debugging

[Previous chapter](Chapter-47-Native-Compilation) · [Course contents](Tutorial) · [Next chapter](Chapter-49-Performance)

## Introduction

A regression test checks a concrete behavior, such as a result, diagnostic, or cleanup invariant. Project commands for create, run, debug, and check are described in [Developer commands](Developer-Commands). `meo check` is not implemented. `meo debug --dap` starts a debug adapter session for an application package. No language server is included yet. A future LSP is meant to reuse the compiler's check-only analysis API.

## Syntax

```powershell
python tests/harness/run.py
python tests/harness/run.py --test-case weak_returns weak_returns_fault
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
string? tìm_tên(bool v_tìm_thấy) {
    if (v_tìm_thấy) {
        return `Mực`;
    }
    return null;
}

void main() {
    int64? v_điểm;
    print(`Điểm ban đầu: ${v_điểm ?? 0}`);
    v_điểm = 42;
    print(`Điểm mới: ${v_điểm}`);

    string? v_tên = tìm_tên(false);
    print(v_tên ?? "Chưa có tên");
    v_tên = tìm_tên(true);
    print(v_tên ?? "Chưa có tên");
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Điểm ban đầu: 0
Điểm mới: 42
Chưa có tên
Mực
```

## Behavior and semantics

Run the fixture against expected output, then vary a single input to cover another path.

## Rules and restrictions

Run named checks from the repo. Compiler fixtures distinguish accepted programs, rejected input, and runtime failures.

## Advanced example

Continue with [the extended examples and rules](Native-Interoperability-and-Development#testing-and-debugging). Use the `--test-case` workflow for a named weak-return fixture and run the full harness separately when testing rejection fixtures. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/14_nullable_values).

## Common mistakes

A successful compile does not confirm runtime output. Check the actual output and exit code.

## Recommended usage

Check expected output, exit status, and cleanup behavior separately.

## Exercises

1. Change a nullable test input and predict its output before running it.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A useful test states its expected outcome and exercises both success and failure paths.
