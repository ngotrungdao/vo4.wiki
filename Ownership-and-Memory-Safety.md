# Ownership and Memory Safety

[Home](Home) · [Language Reference](Language-Reference#ownership-and-members) · [Collections by Example](Collections-by-Example)

A use-after-free happens when code accesses an object after its storage has been freed. A double free happens when code releases the same allocation twice. Meo's managed-object model prevents these at the language level through a single owner, automatic cleanup, and checked weak access. The compiler and its generated C runtime must implement those rules together.

## What the compiler enforces

| Binding | Lifetime rule |
| --- | --- |
| `s_` local | Owns a freshly constructed object until the enclosing scope exits. A strong owner cannot be copied, moved, or reassigned. |
| Static `s_` property | Owns an isolate-local root. It initializes lazily from fresh construction, cannot be reassigned, and is destroyed at isolate shutdown. |
| `e_` field or embedded collection entry | Owns a child constructed directly in that slot. Removal, replacement, or destruction of its parent destroys the child. |
| `w_` reference | Observes an object without keeping it alive. It can be passed to a function or returned as a weak reference. Access uses `?.` even after an explicit null check. |

Only the owner controls destruction. Ordinary Meo code observes expiration through weak references and cannot explicitly free a managed object. A missing or expired weak receiver yields null for a read and skips field writes or method calls. For examples of compiler rejection, see the [owner reassignment test](https://github.com/ngotrungdao/meo/blob/deepseek_work/tests/fixtures/reject_owner_reassignment.meo) and the [embedded transfer test](https://github.com/ngotrungdao/meo/blob/deepseek_work/tests/fixtures/reject_embedded_transfer.meo).

## What happens when an embedded object is removed

Save this as a UTF-8 `.meo` file and compile it as shown in the [Tutorial](Tutorial).

```meo
import std.console { print };
class Note {
    string v_title;
    constructor(string v_title) { this.v_title = v_title; }
}

class Board {
    Note e_note;
}

void main() {
    Board s_board = new Board();
    s_board.e_note = new Note("draft");
    Note w_note = s_board.e_note;
    List<weak Note> s_observers = new List<weak Note>();
    s_observers.add(w_note);
    print(w_note?.v_title ?? "expired");

    s_board.e_note = null;
    print(w_note?.v_title ?? "expired");
    print(s_observers.count());
}
```

```text
draft
expired
0
```

The board owns the note. Clearing the embedded field destroys it, invalidates the standalone weak reference, and automatically removes the weak list entry. Weak-value maps, weak-key maps, and weak sets also remove affected entries automatically.

## How generated C keeps cleanup safe

- **One cleanup record per owned resource.** Register a resource as soon as it is acquired. On cleanup, unlink or consume the record before destroying the resource so another exit path cannot release it again. Scope exit, loop jumps, return, and exception propagation must release the obligations for scopes they leave. Partial construction must release the resources acquired so far.
- **Invalidate observers before reclamation.** Weak handles refer to control blocks. When an owned subtree is destroyed, invalidate its targets before releasing object storage. An old weak handle must stay expired even if a later allocation reuses the object's address.
- **Revalidate after potentially invalidating calls.** In `w_note?.v_title = update_board(s_board);`, the call can remove the note. Preserve the weak handle across argument or right-hand-side evaluation, then resolve it again immediately before the write. If it expired, skip the write and clean up any temporary values.

These rules are described in the [ownership design](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/ownership.md) and implemented across [C code generation](https://github.com/ngotrungdao/meo/tree/deepseek_work/compiler/src/codegen/c) and the [object runtime](https://github.com/ngotrungdao/meo/blob/deepseek_work/runtime/memory/object_runtime.h).

## Checking the compiler and runtime

From a built Windows checkout:

```powershell
python .\tests\harness\run.py
python .\tests\harness\run_asan_tests.py
```

The allocation probe detects unknown and duplicate frees, tracks live allocations, and injects allocation failures to exercise cleanup paths. The optional MSVC AddressSanitizer suite instruments generated C to detect invalid memory accesses. Its `MEO_RUNTIME_VALIDATE` checks weak-reference counts against tracked weak slots. These checks provide regression coverage. A compiler or runtime bug can still violate the language rules. See the [runtime verification notes](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/architecture/runtime.md) and the [installation and test guide](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/guides/installation.md).

Native C code called through `unsafe` must honor its own ownership contracts. A function that receives a borrowed `NativeResource` handle must leave it open and finish using it before returning. An owned `NativeResource.close()` can be called repeatedly from Meo, with the release function invoked once. See the [native resource contract](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#initial-c-interoperability-milestone).

## Common mistakes

Copying a strong owner into another owning slot is rejected. Managed objects cannot be moved, returned as owners, or reparented. Use a weak observation, an embedded child, or `new Class.copy(source)` when an eligible class needs a separate copy. A null check on a weak reference still requires `?.` on the next access.

## Recommended usage

Construct an object directly under its intended owner, and use weak references for cross-links and caller-owned parameters.

## Exercises

Hold weak views of an embedded note in a local variable and a weak set. Replace the note and verify the local view expires and the set becomes empty.

## Summary

Owning slots determine when destruction happens. Weak handles invalidate before storage is reclaimed. Generated cleanup and regression tests protect those rules.
