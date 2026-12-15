# Chapter 39 · Exceptions and Error Handling

[Previous chapter](Chapter-38-Generics) · [Course contents](Tutorial) · [Next chapter](Chapter-40-Imports-and-Modules)

## Introduction

Exceptions let a function report failure to an enclosing handler.

## Syntax

```text
try { ... } catch (ExampleError v_error) { ... } finally { ... }
```

## Basic example

Save this complete program as `lesson.vo4` in your working directory.

```vo4
exception InvalidQuantity {
    int64 v_quantity;
}

int64 doubleQuantity(int64 v_quantity) {
    if (v_quantity < 0) {
        throw InvalidQuantity(v_quantity);
    }
    return v_quantity x 2;
}

void main() {
    try {
        print(doubleQuantity(21));
        print(doubleQuantity(-1));
    } catch (InvalidQuantity v_error) {
        print("Invalid quantity:");
        print(v_error.v_quantity);
    } finally {
        print("Finished");
    }
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\vo4c.exe .\lesson.vo4
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
42
Invalid quantity:
-1
Finished
```

## Behavior and semantics

Throwing exits the call and unwinds local cleanup before the handler receives the payload.

## Rules and restrictions

Custom exceptions can carry fields. A handler catches compatible exceptions. Runtime faults such as integer divide by zero follow fatal cleanup rules.

## Advanced example

Continue with [the extended examples and rules](Advanced-Language-Features#exceptions). Use a nested `try` and rethrow a caught error. Check the order of the inner and outer cleanup output. The course's basic program uses the [repository example](https://github.com/ngotrungdao/vo4/tree/main/examples/49_exceptions).

### Rethrow and observe cleanup

A typed catch can inspect an exception before passing it to an outer handler with `rethrow;`. A universal `catch { ... }` goes after typed handlers. It handles an exception only if no preceding handler matches. In this example the inner `finally` runs during propagation, and the strong local owned by the outer `try` is destroyed before its handler reads the weak view.

```vo4
class Note {}

exception Failure {
    int64 v_code;
}

void relay() {
    try {
        throw Failure(12);
    } catch (Failure v_error) {
        print(`relay caught ${v_error.v_code}`);
        rethrow;
    } finally {
        print("relay finally");
    }
}

void main() {
    Note w_note;
    try {
        Note s_note = new Note();
        w_note = s_note;
        relay();
    } catch (Failure v_error) {
        print(`main caught ${v_error.v_code}`);
        print(w_note == null);
    } catch {
        print("unexpected exception");
    } finally {
        print("main finally");
    }
}
```

Expected output

```text
relay caught 12
relay finally
main caught 12
true
main finally
```

### Catch a built-in conversion exception

Strict conversion throws `ConversionError` on invalid input. Use the corresponding `try...` method when an invalid value is part of normal input handling and a nullable result is appropriate.

```vo4
void main() {
    try {
        "invalid".parseInt64();
    } catch (ConversionError v_error) {
        print("strict conversion failed");
    }
    print("invalid".tryParseInt64() == null);
}
```

Expected output

```text
strict conversion failed
true
```

### Exception values and control-flow rules

- Declare payload fields using supported primitive or string types. Construct the exception in `throw Type(...);` with arguments in field declaration order.
- Exception payloads and catch bindings are immutable. Exception values cannot be assigned to ordinary variables, passed as arguments, or returned from ordinary functions.
- Use `rethrow;` only inside a catch. It propagates the original exception.
- A `finally` block runs when the protected region exits normally, returns, jumps out of the region, or unwinds a catchable exception. If `finally` throws while an exception is pending, the new exception propagates. See the [finally-throw test](https://github.com/ngotrungdao/vo4/blob/main/tests/fixtures/exception_finally_throw.vo4).
- Checked numeric and string conversions can raise `ConversionError`, checked object casts can raise `InvalidCastException`, and checked enum or flags conversions can raise `EnumConversionError`. Filesystem, console, and native string operations also document specific catchable errors. Fatal faults such as integer division by zero and allocation failure do not enter catch handlers.

## Common mistakes

Adding a catch does not make integer division by zero a recoverable exception. Guard the denominator.

## Recommended usage

Validate routine input early so exceptions represent meaningful recoverable failures.

## Exercises

1. Add a second validation rule and test exception payloads and finally output.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

3. Add a second exception type in relay and check which outer handler runs.
4. Move the owner outside the try block and predict the weak-reference output before running the program.

## Summary

Catch expected recoverable errors and keep input validation close to the operation.
