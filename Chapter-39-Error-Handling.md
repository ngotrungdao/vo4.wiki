# Chapter 39 · Exceptions and Error Handling

[Previous chapter](Chapter-38-Generics) · [Course contents](Tutorial) · [Next chapter](Chapter-40-Imports-and-Modules)

## Introduction

Exceptions let a function report failure to an enclosing handler.

## Syntax

```text
try { ... } catch (ExampleError v_error) { ... } finally { ... }
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
exception InvalidQuantity {
    int64 v_quantity;
}

int64 doubleQuantity(int64 v_quantity) {
    if (v_quantity < 0) {
        throw InvalidQuantity(v_quantity);
    }
    return v_quantity * 2;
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
& .\dist\meo.exe .\lesson.meo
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

Continue with [the extended examples and rules](Advanced-Language-Features#exceptions). Use a nested `try` and rethrow a caught error. Check the order of the inner and outer cleanup output. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/49_exceptions).

### Rethrow and observe cleanup

A typed catch can inspect an exception before passing it to an outer handler with `rethrow;`. A universal `catch { ... }` goes after typed handlers. It handles an exception only if no preceding handler matches. In this example the inner `finally` runs during propagation, and the strong local owned by the outer `try` is destroyed before its handler reads the weak view.

```meo
import std.console { print };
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

```meo
import std.console { print };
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
- A `finally` block runs when the protected region exits normally, returns, jumps out of the region, or unwinds a catchable exception. If `finally` throws while an exception is pending, the new exception propagates. See the [finally-throw test](https://github.com/ngotrungdao/meo/blob/deepseek_work/tests/fixtures/exception_finally_throw.meo).
- Checked numeric and string conversions can raise `ConversionError`, checked object casts can raise `InvalidCastException`, and checked enum or flags conversions can raise `EnumConversionError`. Filesystem, console, and native string operations also document specific catchable errors. Integer overflow, underflow, and division by zero are uncatchable arithmetic faults. A failed managed allocation raises `OutOfMemoryException`, which a typed catch or a catch-all can handle.

## Common mistakes

Adding a catch does not make integer division by zero a recoverable exception. Guard the denominator.

## Recommended usage

Validate routine input early so exceptions represent meaningful recoverable failures.

## Practice examples

Save each program in a separate UTF-8 `.meo` file. Compile and run it as shown in the basic example. Predict the output before running it.

### Choose the matching handler

Run the same function with valid input, a missing quantity, and a negative quantity. Predict which handler runs each time.

```meo
import std.console { print };
exception MissingQuantity {}
exception NegativeQuantity {
    int64 v_quantity;
}

int64 validate(int64? v_quantity) {
    if (v_quantity == null) { throw MissingQuantity(); }
    int64 v_count = v_quantity ?? 0;
    if (v_count < 0) { throw NegativeQuantity(v_count); }
    return v_count;
}

void report(int64? v_quantity) {
    try {
        print(validate(v_quantity));
    } catch (NegativeQuantity v_error) {
        print(`Negative: ${v_error.v_quantity}`);
    } catch {
        print("Missing quantity");
    } finally {
        print("Checked");
    }
}

void main() {
    report(4);
    report(null);
    report(-2);
}
```

Expected output

```text
4
Checked
Missing quantity
Checked
Negative: -2
Checked
```

**Try it.** Replace the catch-all with a typed `MissingQuantity` handler. Then add a third exception type and catch it in an outer function.

### Run finally before returning

The caller prints the return value only after the callee has executed its cleanup block. The successful return and the fallback return go through the same cleanup.

```meo
import std.console { print };
int64 read_quantity(string v_input) {
    try {
        return v_input.parseInt64();
    } catch (ConversionError v_error) {
        return 0;
    } finally {
        print("Finished parsing");
    }
}

void main() {
    print(read_quantity("12"));
    print(read_quantity("invalid"));
}
```

Expected output

```text
Finished parsing
12
Finished parsing
0
```

**Try it.** Change the fallback to `-1`. Add an input of `"0"` and explain how its output differs from invalid input.

### Keep the old child when replacement fails

An embedded assignment constructs the replacement before installing it. Here the constructor throws, so the original child stays installed and its weak observer stays live. A later successful replacement expires that observer.

```meo
import std.console { print };
exception InvalidStock {
    int64 v_count;
}

class Item {
    int64 v_count;

    constructor(int64 v_count) {
        if (v_count < 0) { throw InvalidStock(v_count); }
        this.v_count = v_count;
    }
}

class Shelf {
    Item e_item;
}

void main() {
    Shelf s_shelf = new Shelf();
    s_shelf.e_item = new Item(5);
    Item w_original = s_shelf.e_item;

    try {
        s_shelf.e_item = new Item(-1);
    } catch (InvalidStock v_error) {
        print(`Rejected: ${v_error.v_count}`);
    }

    print(s_shelf.e_item?.v_count ?? 0);
    print(w_original == null);
    s_shelf.e_item = new Item(8);
    print(s_shelf.e_item?.v_count ?? 0);
    print(w_original == null);
}
```

Expected output

```text
Rejected: -1
5
false
8
true
```

**Try it.** Move the successful replacement inside the catch. Predict when the original weak observer will expire, then verify the output.

## Exercises

1. Add a second validation rule and test exception payloads and finally output.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

3. Add a second exception type in relay and check which outer handler runs.
4. Move the owner outside the try block and predict the weak-reference output before running the program.

## Summary

Catch expected recoverable errors and keep input validation close to the operation.
