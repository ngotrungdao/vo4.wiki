# Chapter 42 · Atomic Blocks

[Previous chapter](Chapter-41-Asynchronous-Programming) · [Course contents](Tutorial) · [Next chapter](Chapter-43-Isolates)

## Introduction

An `atomic` block keeps the current isolate from switching tasks while the block runs. Other isolates can still run.

## Syntax

```meo
atomic {
    v_count = v_count + 1;
}
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };

void main() {
    int64 v_count = 0;
    atomic {
        v_count = v_count + 1;
        v_count = v_count + 1;
    }
    print(v_count);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
2
```

## Behavior and semantics

No other task in the same isolate runs between the two updates. Return, break, continue, exceptions, and cancellation restore the previous atomic depth. Changes already made remain visible after an exception.

## Rules and restrictions

- Blocks nest.
- The compiler forbids suspension and isolate creation inside an atomic block.
- Use `trySend` and `tryReceive` for nonblocking channel access.
- A native call inside the block requires `unsafe`. An `atomic_safe` declaration promises that the C function does not suspend or switch tasks. The compiler cannot verify that promise.
- A blocked native call can stall the worker.

## Advanced example

A new `async` task waits for a scheduling opportunity after the outermost atomic block. If its owner leaves scope first, the task can be cancelled before it starts.

## Common mistakes

Calling `send`, `receive`, `await`, or `yield` inside an atomic block is rejected. Those operations can suspend the current task.

## Recommended usage

Keep atomic sections short and limited to isolate-local updates.

## Exercises

1. Update two locals inside one atomic block and print both after the block.
2. Move a `yield()` into the block and read the compiler diagnostic.

## Summary

Atomic blocks suppress task switches inside one isolate. They do not stop other isolates or interrupt native code.
