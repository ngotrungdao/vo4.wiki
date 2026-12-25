# Chapter 44 · Channels

[Previous chapter](Chapter-43-Isolates) · [Course contents](Tutorial) · [Next chapter](Chapter-45-Concurrency-Safety)

## Introduction

A channel is a bounded queue with separate sender and receiver endpoints. The strong local owns the channel.

## Syntax

```meo
Channel<string> s_jobs = new Channel<string>(0, 1024);
Sender<string> v_tx = s_jobs.sender();
Receiver<string> v_rx = s_jobs.receiver();
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };

void main() {
    Channel<string> s_jobs = new Channel<string>(0, 1024);
    Sender<string> v_tx = s_jobs.sender();
    Receiver<string> v_rx = s_jobs.receiver();
    Isolate<void> s_worker = isolate {
        v_tx.send("ready");
    };
    string v_item = "unchanged";
    if (v_rx.receive(v_item) == ChannelStatus.Received) {
        print(v_item);
    }
    await s_worker;
    s_jobs.close();
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
ready
```

## Behavior and semantics

A capacity of zero requires a sender and a receiver to rendezvous. `send` and `receive` suspend only the calling task when necessary. `trySend` and `tryReceive` never suspend. Only `ChannelStatus.Received` replaces the receive local.

## Rules and restrictions

- The channel owner must be a strong local. Static channel fields are prohibited.
- Give other tasks or isolates copies of the sender or receiver. A copy cannot keep the channel alive.
- Only the owner can close the channel.
- The first constructor argument bounds buffered message count. The second is a positive queued-byte limit.
- Messages may be primitives, enums, strings, eligible nullable values, and eligible structs. References, endpoints, callables, exceptions, and native handles are excluded.
- `send` and `receive` are not allowed in `finally`.
- Destroying the owner discards buffered messages and wakes pending operations with `Expired`.

## Advanced example

`close()` returns `ChannelStatus.Closed` even on repeated calls. Receivers drain accepted messages before seeing `Closed`.

## Common mistakes

Sending a class reference through a channel is rejected. Copy a plain snapshot, or keep the object inside one isolate.

## Recommended usage

Own the channel in the scope that should end communication, and pass endpoint copies to workers.

## Exercises

1. Create a channel with capacity 1, send one string, and receive it.
2. Close the channel and print the status of a later receive.

## Summary

Channels copy eligible messages between tasks and isolates. The owner controls close and destruction.
