# Advanced Language Features

[Tutorial](Tutorial) · [Functions](Functions) · [Language Reference](Language-Reference)

## Closures and callbacks

A callable alias describes a signature. A function, closure, or compatible bound method can be passed to code that expects that signature. Value captures preserve the captured value. Bound instance methods observe their receiver weakly, so a stored callback can outlive the target it observes. Start by running the [callbacks example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/52_callbacks), then trace which variables belong to the closure and which objects remain caller-owned.

## Generics

A generic declaration introduces a type parameter, for example `T identity<T : value>(T v_input)`. Use explicit arguments such as `identity<int64>(42)` or let the compiler infer a type when it has enough information. A constraint describes the operations a generic body can rely on. See the [generic function tutorial](Functions#generic-functions-and-callable-values) and [constraint examples](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/74_generic_constraints).

## Exceptions

Use `exception Name { ... }` to define an error value. `throw` leaves the current computation. A compatible `catch` can handle the exception, and `finally` runs when control leaves the protected region through normal flow or catchable exception propagation.

```meo
import std.console { print };
exception InvalidQuantity {
    int64 v_quantity;
}

int64 double_quantity(int64 v_quantity) {
    if (v_quantity < 0) {
        throw InvalidQuantity(v_quantity);
    }
    return v_quantity * 2;
}

void main() {
    try {
        print(double_quantity(21));
        print(double_quantity(-1));
    } catch (InvalidQuantity v_error) {
        print(v_error.v_quantity);
    } finally {
        print("Finished");
    }
}
```

Expected output

```text
42
-1
Finished
```

Reserve catches for errors your code can handle. Integer arithmetic faults terminate after runtime cleanup. A failed managed allocation raises catchable `OutOfMemoryException`. Use a guard for expected cases such as a possibly zero divisor. See the [exception contract](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#exceptions).

## Modules and packages

A source file can start with `module name;` and import another module. Export a top-level declaration with `public`. The [module example](Getting-Started#6-split-a-program-into-modules) shows two sibling module directories. Use an alias such as `import geometry as geo;` to qualify calls as `geo.area(...)`.

A package groups sources and local dependencies through `meo.toml`. Run `meo build` from the package directory. Start with the [local package example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/53_local_packages) before adding native build inputs.

## Practice

1. Call an existing generic function with two value types and verify both results.
2. Add a second validation error to the exception example. Test success and both failure paths.
3. Move the validation function into an imported module. Export the declarations the caller needs.
