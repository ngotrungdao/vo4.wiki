# Chapter 41 · Asynchronous Programming

[Previous chapter](Chapter-40a-Packages) · [Course contents](Tutorial) · [Next chapter](Chapter-42-Atomic-Blocks)

## Introduction

A task is cooperative work queued on the current isolate. `async` starts that task. It does not start a thread.

## Syntax

```meo
import std.console { print };
Task<int64> s_work = async {
    yield();
    return 3;
};
print(await s_work);
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };

void main() {
    int64 v_base = 20;
    Task<int64> s_work = async {
        yield();
        return v_base + 1;
    };
    Task<int64> w_work = s_work;
    Task<void> s_reader = async {
        print(await w_work);
    };
    await s_reader;
    print(await s_work);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
21
21
```

## Behavior and semantics

The strong local owns the task. A weak reference observes it and does not keep it alive. `await` suspends the calling task. `yield()` gives other runnable tasks a turn. Ordinary functions can suspend.

## Rules and restrictions

- An `s_` local or an `e_` class field owns a task. Bare launches and ownership transfers are rejected.
- Task results may be void, plain values, strings, or value structs without object references.
- Every successful await copies the retained result.
- Destroying an unfinished task cancels it. A task cannot catch its own cancellation.
- `finally` cannot suspend.
- Captures follow closure rules. Values are copied at launch. A closure may not capture a strong owner or an embedded object.

## Advanced example

Use `Task<void>` for work without a result. An unhandled task exception is retained and raised again on each await. See [Concurrency safety](Chapter-45-Concurrency-Safety).

## Common mistakes

Treating `async` as a thread leaves isolate and channel rules unused. Waiting on a task after its owner is gone observes cancellation rather than a live result.

## Recommended usage

Keep the task owner in the scope that should cancel unfinished work, and await through a weak reference when another task only needs the result.

## Exercises

1. Launch a task that yields once and returns a string. Await it twice and print both results.
2. Drop the strong owner before awaiting through a weak reference and record the diagnostic or exception.

## Summary

Tasks run cooperatively inside one isolate. Ownership decides when unfinished work is cancelled.
