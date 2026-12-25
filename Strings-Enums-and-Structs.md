# Strings, Enums, and Structs

[Tutorial](Tutorial) · [Language Reference](Language-Reference)

## Strings

A `string` is an immutable UTF-8 value. Double quotes delimit plain text. Backticks delimit templates, which evaluate expressions inside `${...}`. Assign a new string to replace a variable's value.

```meo
import std.console { print };
void main() {
    string v_name = "Bình";
    string v_message = `  Hello, ${v_name}!  `;
    print(v_message.trim());
    print(v_name.byteLength());
    print(v_name.codePointCount());
    print(v_message.contains(v_name));
}
```

Expected output

```text
Hello, Bình!
5
4
true
```

A character can occupy multiple UTF-8 bytes. Use code-point indexes with `slice(start, end)`, with an exclusive end. Use `byteLength()` for storage size. To call methods on a nullable string, first supply a fallback such as `(v_name ?? "").trim()`. See [all string methods](Language-Reference#strings).

## Enumerations

An enum is a value type with named choices. Declare a representation after `:` if needed. Members can have explicit numbers, and later ordinary enum members can advance automatically. Use `Type.Member` to name a value. A switch expression can map all members to another value.

```meo
import std.console { print };
enum Status : uint8 {
    Pending = 1,
    Running,
    Done
}

void main() {
    Status v_status = Status.Running;
    string v_message = switch (v_status) {
        case Status.Pending => "Waiting",
        case Status.Running => "Working",
        case Status.Done => "Finished"
    };
    print(v_message);
    print(v_status.toInt64());
}
```

Expected output

```text
Working
2
```

An enum switch without a catch-all must cover all possibilities. Use the checked enum conversion APIs to interpret external numeric values. Flags represent combinations and have their own membership operations. See [enums and switch](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#enums-and-switch) and the [flags example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/64_flags).

## Structs

A struct groups values into a single value type. With no custom constructor, pass fields in declaration order to `TypeName(...)`. A struct assignment copies the fields. Its methods use `this.`. The compiler infers whether a method mutates the receiver from its body.

```meo
import std.console { print };
struct Point {
    int64 v_column;

    void shift(int64 v_delta) {
        this.v_column = this.v_column + v_delta;
    }
}

void main() {
    Point v_original = Point(3);
    Point v_copy = v_original;
    v_copy.shift(4);
    print(v_original.v_column);
    print(v_copy.v_column);
}
```

Expected output

```text
3
7
```

A mutating method requires writable storage. For example, assign a temporary point to a local before calling `shift`. Struct fields can contain strings and nested struct values. For shared managed identity, use a [class](Classes).

## Practice

1. Print the code point found by slicing `"Bình"` from index 1 through index 2.
2. Add a fourth status and update the switch. Observe the compiler diagnostic before adding the new branch.
3. Add a second coordinate to `Point` and verify that changing a copied point leaves both original fields unchanged.
