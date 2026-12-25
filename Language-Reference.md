# Meo Language Reference

[Home](Home) · [Tutorial](Tutorial)

This page covers the core language implemented in `compiler/`. See the [repository syntax reference](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md) for generics, exceptions, enums and switch, static members, callbacks, packages, native interop, and built-in modules.

- [Source and types](#source-and-types)
- [Expressions and control flow](#expressions-and-control-flow)
- [Functions and modules](#functions-and-modules)
- [Ownership and members](#ownership-and-members)
- [Classes, interfaces, and structs](#classes-interfaces-and-structs)
- [Strings](#strings)
- [Collections](#collections)
- [Compiler commands](#compiler-commands)

## Language guide

- [Variables and Types](Variables-and-Types) explains declarations, built-in types, defaults, scope, and ownership prefixes.
- [Functions](Functions) covers parameters, return values, overloads, recursion, generics, and callable values.
- [Classes](Classes) describes fields, constructors, instance and static members, and visibility.
- [Inheritance and Interfaces](Inheritance-and-Interfaces) covers base construction, virtual dispatch, abstract classes, interfaces, and casts.

## Worked examples

- [Variables and Functions](Variables-and-Functions) shows Japanese, English, and Vietnamese names, plus positional calls, overloads, named arguments, and recursion.
- [Control Flow and Operators](Control-Flow-and-Operators) covers arithmetic, precedence, conditions, and loops.
- [Collections by Example](Collections-by-Example) runs through every List, Map, and Set method, including weak and embedded entries.
- [Classes, Inheritance, and Interfaces](Object-Oriented-Programming) shows constructors, dispatch, abstract classes, and interface parameters.

## Source and types

Save source files as UTF-8 with a `.meo` extension. Identifiers are case-sensitive and can include letters such as `đ`, underscores, and digits after the first character. Multiplication uses `*` and division uses `/`. Use `//` for line comments and `/* ... */` for block comments. End declarations and simple statements with a semicolon. Braces delimit blocks.

| Type | Meaning |
| --- | --- |
| `int8`, `int16`, `int32`, `int64` | Signed fixed-width integers |
| `uint8`, `uint16`, `uint32`, `uint64` | Unsigned fixed-width integers |
| `float32`, `float64` | Single- and double-precision floating point |
| `bool` | `true` or `false` |
| `char4` | One Unicode scalar |
| `string` | Immutable UTF-8 text |
| `T?` | Nullable form of a scalar, string, enum, flags, or struct value |
| `void` | Function or method with no result |
| Struct name | Value copied on assignment and argument passing |
| Class or interface name | Managed object type, with ownership determined by the declaration |
| `List<T>`, `Map<K, V>`, `Set<T>` | Built-in managed collections |

Declarations put the type first, as in `int64 v_count = 3;`. An uninitialized nullable value starts as `null`. Use `??` to supply a fallback, for example `v_count ?? 0` for an `int64?`. The fallback is evaluated only when needed. Compare with `null` using `==` or `!=`. An expression that requires an ordinary value must receive a compatible non-nullable result.

## Expressions and control flow

Binary operators appear below from highest to lowest precedence. Group expressions with parentheses to control evaluation.

| Operators | Meaning |
| --- | --- |
| `*`, `/`, `%` | Multiply, divide, remainder |
| `+`, `-` | Add, subtract. `+` also concatenates strings |
| `<`, `<=`, `>`, `>=` | Ordering comparisons |
| `==`, `!=` | Equality comparisons |
| `&&` | Short-circuit logical AND |
| <code>&#124;&#124;</code> | Short-circuit logical OR |
| `??` | Null coalescing |

Unary `-` negates a number. Calls, member access, and indexing use `f(...)`, `receiver.member` or `receiver?.member`, and `collection[index]`. Integer overflow, underflow, and division by zero are uncatchable arithmetic faults. The runtime cleans up and the process exits. Wrapping and saturating operations are not implemented.

- `if (condition) { ... }` supports `else if` and `else`.
- `while (condition) { ... }` repeats while its Boolean condition holds.
- `for (Type v_item in collection) { ... }` iterates collection contents. Use a `w_` binding for an object element and two bindings for map keys and values.
- `break;` exits the current loop. `continue;` proceeds to its next iteration.
- `return expression;` returns a value. Use `return;` to exit a void function early.

## Functions and modules

A program starts at `void main()`. Declare a function as a return type, name, parameter list, and body. `print(value)` writes a line after `import std.console { print };`. Use a template string to print multiple values on one line.

Positional arguments follow parameter order. A trailing brace group declares required named arguments, which callers address by their full parameter names.

```meo
import std.console { print };
int64 score(int64 v_base, {int64 v_bonus}) {
    return v_base + v_bonus;
}

void main() {
    print(score(7, v_bonus = 2));
}
```

Pass multiple source files to the compiler to build one program. Files can also declare a module with `module geometry;` before their imports and declarations. Declarations marked `public` are visible to other modules.

| Import | Use |
| --- | --- |
| `import geometry;` | `geometry.area(6, 7)` |
| `import geometry as geo;` | `geo.area(6, 7)` |
| `import geometry { Point, area };` | `Point(1, 2)` or `area(6, 7)` |

For automatic loading on Windows, place imported modules in sibling directories under a common project root. For example, compiling `demo/app/main.meo` lets the compiler find `demo/geometry/*.meo` for an import of `geometry`. Each loaded source file declares its corresponding module.

## Ownership and members

See [Ownership and Memory Safety](Ownership-and-Memory-Safety) for cleanup and lifetime checks. A static `s_` field can own a lazily initialized root, which is cleaned up at shutdown. A weak return uses `weak ClassName` as its result type and preserves the original owner.

A prefix is part of the name and tells the compiler how to treat the binding.

| Prefix | Where used | Semantics |
| --- | --- | --- |
| `v_` | Value locals, fields, and parameters | Holds a value |
| `s_` | Managed locals and class static properties | Owns an object created with `new`. A local owner lasts until its scope exits. A static strong property is an isolate-owned root |
| `w_` | Managed locals, fields, and parameters | Observes an object and becomes null when it dies |
| `e_` | Managed fields | Owns an embedded child of the enclosing object |

Strong locals and static strong properties are initialized with fresh construction and cannot be copied, moved, or reassigned. An eligible class can be copied into a new owner with `new Class.copy(source)`. That copy is a separate object. It does not transfer ownership. Pass an object to a `w_` parameter to let the callee use it while its original owner retains ownership. Where an embedded child is assigned, use `new ClassName(...)` to create it or `null` to remove it. Replacing or removing a child destroys it and invalidates weak references to it.

Use `.` on a strong receiver, as in `s_note.v_title`. Use `?.` on weak and embedded receivers, as in `w_note?.v_title` or `s_parent.e_note?.v_title`. An absent receiver yields a null result for a value read and skips a member write. Normal class methods access their receiver as `this?.member`. Class constructors initialize it as `this.member`.

Prefix a private member name with an additional underscore, for example `_v_title`. Declare a member `protected` to allow access from its class and subclasses. Ordinary class members are accessible outside the class.

## Classes, interfaces, and structs

- Declare a managed object with `class Name { ... }` and create it with `new Name(...)`. A class with no explicit constructor can be created with `new Name()`.
- Write a constructor as `constructor(parameters) { ... }`. A derived class uses `class Child extends Base`. When calling a base constructor explicitly, put `super(...)` first in the constructor body. Supply a base call when the base requires arguments.
- Ordinary methods are nonvirtual. Mark a base method `virtual` and use `override` on a matching derived method to enable dynamic dispatch.
- An `interface` declares method signatures. A class explicitly declares conformance with `implements InterfaceName`, or lists multiple interfaces separated by commas. Interface-typed weak references can observe implementing instances.
- An `abstract class` may declare abstract methods. Concrete subclasses must implement inherited abstract methods. Interfaces and abstract classes cannot be constructed.
- A `struct` is a value type. Its fields can hold values including strings, enums, and nested structs. See the [managed struct example](https://github.com/ngotrungdao/meo/blob/deepseek_work/examples/48_managed_structs/main.meo) for strings and cleanup. Construct a struct with `Name(...)` using its constructor or the field-order initializer. Struct methods use `this.member`. A method that mutates the receiver requires writable storage.

```meo
import std.console { print };
struct Point {
    int64 v_x;
    int64 v_y;
}

void main() {
    Point v_original = Point(2, 3);
    Point v_copy = v_original;
    v_copy.v_x = 8;
    print(v_original.v_x);
}
```

## Strings

Double quotes delimit ordinary strings. Backticks delimit templates with `${expression}` interpolation. String methods return values and leave the source string intact. Use `??` to supply a string before calling methods on a nullable string, for example `(v_label ?? "").trim()`.

| Method | Result |
| --- | --- |
| `byteLength()`, `codePointCount()` | Length in UTF-8 bytes or Unicode code points |
| `contains(text)`, `containsAny(chars)`, `containsRune(codePoint)` | Whether the string contains the substring, any listed code point, or the specified integer code point |
| `startsWith(text)`, `endsWith(text)` | Whether the prefix or suffix matches |
| `indexOf(text)`, `lastIndexOf(text)` | Zero-based code point index, or `-1` if absent |
| `count(text)` | Number of non-overlapping occurrences |
| `slice(start, end)` | Text from the start code point up to but excluding the end. Invalid bounds fault |
| `trim()`, `trimSpace()` | Text with surrounding whitespace removed |
| `trimChars(chars)`, `trimLeft(chars)`, `trimRight(chars)` | Text with listed code points removed from the ends, left, or right |
| `trimPrefix(text)`, `trimSuffix(text)` | Text with one matching prefix or suffix removed |
| `replace(old, replacement, limit)`, `replaceAll(old, replacement)` | Text with up to the specified number of matches replaced, or all matches replaced. A negative limit replaces all matches |
| `repeat(times)` | Repeated text. Zero produces an empty string and a negative count faults |
| `toLower()`, `toUpper()`, `toTitle()` | Unicode case transformations |
| `equalFold(other)`, `compare(other)` | Unicode case-folded equality, or a negative, zero, or positive ordering result |

## Collections

Construct an empty collection with `new List<T>()`, `new Map<K, V>()`, or `new Set<T>()`. Structural changes to a collection during iteration can raise a runtime fault. Iterate first and apply structural changes after the loop.

### Lists

Use `List<T>` for values, `List<weak ClassName>` for observers, or `List<embed ClassName>` for owned children. Indexes are zero-based. Out-of-range accesses fault. Value and weak slots support `list[index] = value`. Embedded slots use `replaceAt(index, new ClassName(...))`. Weak entries disappear when their target dies. Inserting null into a weak list faults, while assigning null to an existing weak slot removes it and shifts later indexes.

| Methods | Effect |
| --- | --- |
| `add(value)`, `insertAt(index, value)` | Append or insert an element. Insertion accepts `count()` as the end position |
| `replaceAt(index, value)` | Replace an existing element. For an embedded list, supply `new ClassName(...)` |
| `removeAt(index)`, `clear()` | Remove an element by index or empty the list |
| `count()`, `isEmpty()`, `capacity()`, `reserve(size)` | Query length, emptiness, or capacity, or reserve storage |
| `contains(value)`, `indexOf(value)`, `lastIndexOf(value)` | Search for a value or object identity. Index searches return `-1` on a miss |
| `remove(value)`, `removeAll(value)` | Remove the first or every match, returning success or the number removed, respectively |
| `removeExpired()` | Weak-list compatibility method. Returns zero after automatic cleanup |
| `join(separator)` | Combine the items of a `List<string>` into one string |

For embedded lists, `add` and `insertAt` take a fresh `new ClassName(...)`. Indexing or iterating object lists allows the caller to observe elements.

### Maps

Value map keys can be `int64`, `bool`, `string`, enums, flags, structs made from eligible key fields, and their nullable forms. Maps can store values, weak objects (`Map<K, weak T>`), or embedded objects (`Map<K, embed T>`). Object keys use identity and can be weak (`Map<weak T, V>`) or embedded (`Map<embed T, V>`). A missing key reads as null. For nullable value maps, `containsKey(key)` distinguishes a missing entry from a stored null. When a weak key or weak value expires, its entry disappears.

| Methods or syntax | Effect |
| --- | --- |
| `map[key] = value` | Insert or update a value or weak entry |
| `insert(key, value)` | Insert a new entry. A duplicate key faults |
| `replace(key, new ClassName(...))` | Replace an embedded entry. A missing key faults |
| `remove(key)`, `containsKey(key)` | Remove or check for an entry. Both return a Boolean |
| `count()`, `isEmpty()`, `clear()` | Query size or empty the map |
| `removeExpired()` | Weak-value map compatibility method. Returns zero after automatic cleanup |

Embedded entries require a fresh constructor expression on insertion or replacement. Iterate in insertion order with `for (string v_key in s_map)` for keys or `for (string v_key, int64 v_value in s_map)` for pairs in a `Map<string, int64>`. Use a weak binding for an object value in pair iteration.

### Sets

Value set elements use the same supported value types as map keys. `Set<weak T>` compares object identity and removes expired targets automatically. `Set<embed T>` owns objects added with `add(new T(...))`; membership and removal use a live reference to that same object. Iterate in insertion order. Use `add(value)`, `remove(value)`, and `contains(value)` to change or check membership. `add` returns false for a duplicate, and `remove` returns false for an absent element. `count()`, `isEmpty()`, and `clear()` work as on maps.

`union(other, destination)`, `intersection(other, destination)`, and `difference(other, destination)` write the result into the supplied destination. Difference keeps the receiver's elements that are absent from `other`. For value and weak sets, the destination can be either input. Operations on two embedded sets write observations into a `Set<weak T>` destination.

## Compiler commands

Use `--no-weak-sets` or `--no-weak-map-keys` to disable the respective types at compile time. Run `meo build` from a package directory to build a local package. See the [package example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/53_local_packages).

```text
meo source.meo [more.meo ...]
meo --emit-c source.meo [more.meo ...] [output.c]
```

The first form builds an executable with the first source file's base name beside that source file. The second emits C and defaults to a `.c` file beside the first input when no output path is given. Project commands are described in [Developer commands](Developer-Commands). See the [repository samples](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples) for more complete programs.
