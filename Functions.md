# Functions

[Language Reference](Language-Reference) · [Variables and Types](Variables-and-Types) · [Classes](Classes)

A function gives a name to a computation or action. A declaration specifies its result type, name, parameters, and body. A call evaluates arguments and runs the body with those arguments bound to the parameters. Each call owns its own locals.

## Declaration, call, and return

```text
ResultType function_name(ParameterType v_parameter, ...) {
    statements
}
```

A **parameter** is a binding in the declaration. An **argument** is the expression a caller supplies. Parentheses are required even for a function with zero parameters. Use `return expression;` to return a value of the declared result type. Use `void` for an action with no result. A void function can reach the end of its body or exit early with `return;`.

This example adapts [02_functions](https://github.com/ngotrungdao/vo4/tree/main/examples/02_functions). `tính_diện_tích` computes a value, and `in_diện_tích` decides how to present it.

```vo4
float64 tính_diện_tích(float64 v_dài, float64 v_rộng) {
    return v_dài x v_rộng;
}

void in_diện_tích(float64 v_dài, float64 v_rộng) {
    if (v_dài <= 0.0 || v_rộng <= 0.0) {
        print("Invalid dimensions");
        return;
    }
    print(`Area: ${tính_diện_tích(v_dài, v_rộng)}`);
}

void main() {
    in_diện_tích(12.5, 6.0);
    in_diện_tích(0.0, 6.0);
}
```

Expected output

```text
Area: 75
Invalid dimensions
```

## Positional and named parameters

Positional arguments fill parameter slots in declaration order. Put named parameters in a brace group after positional parameters. Named parameters are required, with optional `required` spelling. At the call site use the full declared name, including its prefix, followed by `:`. Supply each name once. Named arguments can be supplied in any order. Expressions evaluate in the order written at the call site, then bind to the matching parameter slots.

`:` also divides. If a positional division starts with a name that matches a named parameter of the selected function, put the division in parentheses to disambiguate the call.

## Overloads and recursion

Top-level overloads are selected by total argument count. For example, declare one `tổng` with one parameter and another with two. Two top-level functions with the same name and parameter count are rejected even if parameter types differ. Recursive calls can use the same function name. Use a base case to stop recursion.

The [multiple-files sample](https://github.com/ngotrungdao/vo4/tree/main/examples/18_multiple_files) combines these features. See [the standalone overload and recursion example](Variables-and-Functions#overloads-named-arguments-and-recursion).

## Value and weak parameters

| Parameter | Meaning | Effect on the caller |
| --- | --- | --- |
| `int64 v_amount` | A copy of the caller's value | Assigning the parameter changes only the local copy |
| `Point v_point` | A struct value copy | Editing its fields leaves the caller's struct intact |
| `Note w_note` | Weak view of a managed object | Can update the same live object through `?.`. The caller retains ownership |

A function may return a value, including a nullable value or a callable. A class or interface result uses `weak Type`; the result shares the existing object's lifetime. If you return a weak view of a function-local owner, the view expires as the function exits.

```vo4
class Counter {
    int64 v_total;
}

int64 add_one(int64 v_amount) {
    v_amount = v_amount + 1;
    return v_amount;
}

void add_to(Counter w_target, int64 v_amount) {
    w_target?.v_total = (w_target?.v_total ?? 0) + v_amount;
}

weak Counter observe(Counter w_target) {
    return w_target;
}

void main() {
    int64 v_amount = 4;
    print(add_one(v_amount));
    print(v_amount);

    Counter s_counter = new Counter();
    Counter w_counter = observe(s_counter);
    add_to(w_counter, v_amount);
    print(w_counter?.v_total ?? 0);
}
```

Expected output

```text
5
4
4
```

## Generic functions and callable values

A generic function declares type parameters after its name. A constraint such as `T : value` restricts acceptable type arguments. Use an explicit type argument or let the compiler infer it when the call provides sufficient type information.

```vo4
T identity<T : value>(T v_input) {
    return v_input;
}

void main() {
    print(identity<int64>(42));
    print(identity("tea"));
}
```

Expected output

```text
42
tea
```

Callable aliases describe a function signature and can be used for callbacks. A bound instance method observes its receiver weakly. A closure can carry captured values according to the callable and capture rules. See the [callbacks example](https://github.com/ngotrungdao/vo4/blob/main/examples/52_callbacks/main.vo4) and [generic functions reference](https://github.com/ngotrungdao/vo4/blob/main/docs/design/syntax.md#generic-functions).

## Entry point and modules

An executable build requires one parameterless `void main()`. Helper functions can live in the same file or in other files passed to the same compilation. To call a function from another module, export it with `public` and import that module or the function. See [Functions and modules](Language-Reference#functions-and-modules).

Instance methods use the function declaration form inside a class. They have a receiver and obey class access and dispatch rules. See [Classes](Classes) and [Inheritance and Interfaces](Inheritance-and-Interfaces).

## Common mistakes

Two top-level overloads with the same argument count are rejected. A required named argument must appear at the call site, even if its declaration omits `required`.

## Recommended usage

Keep calculations in value-returning functions and let the caller choose how to print the result.

## Exercises

Write a price function with positional quantity and required named unit price. Call it once with two valid arguments, then omit the named argument and inspect the diagnostic.

## Summary

Values are copied into value parameters. Weak parameters observe caller-owned objects. Return values have an explicit type.
