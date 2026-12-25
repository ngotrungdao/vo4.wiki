# Chapter 43 · Isolates

[Previous chapter](Chapter-42-Atomic-Blocks) · [Course contents](Tutorial) · [Next chapter](Chapter-44-Channels)

## Introduction

An isolate has its own managed heap, statics, and task scheduler. Isolates run in parallel on a bounded pool of pinned workers. Worker migration remains planned.

## Syntax

```meo
import std.console { print };
Isolate<int64> s_worker = isolate {
    return 42;
};
print(await s_worker);
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };

void main() {
    int64 v_base = 21;
    Isolate<int64> s_worker = isolate {
        return v_base * 2;
    };
    v_base = 0;
    print(await s_worker);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
42
```

## Behavior and semantics

The parent copies plain values, strings, eligible unmanaged structs, and direct channel endpoints before launch. The child sees the copied `v_base`, so changing the parent local afterward does not change the result. `await` parks only the calling task.

## Rules and restrictions

- An `s_` local or `e_` class field owns the isolate. A `w_` reference does not keep it alive.
- References, callables, native pointers, and C records cannot cross the isolate boundary.
- Use `Isolate<void>` when the isolate returns no result.
- Losing the owner before completion requests cooperative termination and wakes pending waiters with `IsolateCancelledException`.
- An unhandled worker error becomes `IsolateException` in the awaiting isolate. The original exception object does not cross threads.
- Bare launches and ownership transfers are rejected.
- When `main` returns, the runtime stops accepting new tasks, isolates, and channels, then shuts down.

## Advanced example

Use a [channel](Chapter-44-Channels) when isolates need to exchange structured messages after launch.

## Common mistakes

Capturing a class instance or a weak reference in an isolate body is rejected. Copy the plain values the worker needs, or send messages through a channel.

## Recommended usage

Give each isolate the values it needs at launch, and keep shared mutable managed state out of the design.

## Exercises

1. Start an isolate that returns a string copied from the parent.
2. Await the same isolate twice and print both copies.

## Summary

Isolates separate heaps and run in parallel. Only eligible copied values and channel endpoints cross the boundary.
