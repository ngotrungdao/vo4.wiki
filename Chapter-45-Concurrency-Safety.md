# Chapter 45 · Concurrency Safety

[Previous chapter](Chapter-44-Channels) · [Course contents](Tutorial) · [Next chapter](Chapter-46-C-Interoperability)

## Introduction

Concurrency safety comes from isolate-local heaps, single owners, and copied messages. There is no shared mutable managed heap.

## Syntax

```meo
Isolate<void> s_worker = isolate {
    yield();
};
await s_worker;
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };

void main() {
    Task<int64> s_work = async {
        return 7;
    };
    print(await s_work);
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
7
7
```

## Behavior and semantics

Each await receives its own copy of a completed result. Cyclic task waits are fatal. An already expired weak task or isolate yields null for a non-void await. Cancellation during a pending wait raises `TaskCancelledException` or `IsolateCancelledException`.

## Rules and restrictions

- Class static state is isolate-local. One isolate cannot read another isolate's statics directly.
- Owner destruction cancels unfinished tasks and requests isolate termination.
- `finally` cannot suspend.
- A synchronous native call can stall every isolate on its worker. Cancellation takes effect when control returns to a runtime checkpoint.
- Shutdown can wait indefinitely for a native provider that never acknowledges final access.
- Worker migration remains planned.

## Advanced example

Read [Tasks](Chapter-41-Asynchronous-Programming), [Atomic blocks](Chapter-42-Atomic-Blocks), [Isolates](Chapter-43-Isolates), and [Channels](Chapter-44-Channels) together when a program uses more than one of those forms.

## Common mistakes

Assuming another isolate will run while the current worker is blocked in native code can deadlock shutdown. Keep native calls short, or finish them before relying on other isolates.

## Recommended usage

Treat cancellation, channel status, and isolate failure as part of the program result, and keep ownership of tasks, isolates, and channels explicit.

## Exercises

1. Await a completed task twice and confirm both results match.
2. Start a second task that awaits the first, then print the order of the two results.

## Summary

Isolates do not share mutable managed objects. Ownership, copied messages, and cancellation define what remains safe across tasks and workers.
