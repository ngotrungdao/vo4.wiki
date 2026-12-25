# Variables and Types

[Language Reference](Language-Reference) · [Tutorial](Tutorial) · [Home](Home)

A variable is named storage. Its declared type determines what it can hold. A variable's location determines where it is visible, and its prefix determines whether it holds a value, owns an object, or observes one.

Each complete example has its own `main`. Save it in a separate UTF-8 `.meo` file and run it using the [Tutorial](Tutorial).

## Declare, initialize, assign, and read

The declaration format is `Type prefix_name = expression;`. The initializer supplies the first value. A later assignment uses the existing name and can change the value within the declared type. An expression such as `v_count + 1` reads the variable without changing it.

Meo accepts Unicode identifiers in UTF-8 source. Keep the prefix in ASCII and choose a descriptive name. These are three independent variables, each naming a quantity.

| Language | Example | Meaning |
| --- | --- | --- |
| Japanese | `int64 v_個数 = 3;` | Quantity |
| English | `int64 v_quantity = 3;` | Quantity |
| Vietnamese | `int64 v_số_lượng = 3;` | Quantity |

Names are case-sensitive. Digits can follow the first character. Underscores can separate words. Multiplication uses `*` and division uses `/`. See [Variables and Functions](Variables-and-Functions#variable-names-in-three-languages) for a working multilingual program.

## Four binding prefixes

The four prefixes describe storage and ownership. They are independent of the number of data types available.

| Prefix | Meaning | Example | Assignment |
| --- | --- | --- | --- |
| `v_` | Value | `int64 v_count = 3;` | Put a compatible value in the slot |
| `s_` | Strong owner | `Note s_note = new Note();` | Initialize with fresh construction. The binding cannot be reassigned |
| `w_` | Weak observer | `Note w_note = s_note;` | Change the observed object or assign null |
| `e_` | Embedded owner | `Note e_note;` inside a class | Construct a fresh child in the slot or clear it with null |

An additional leading underscore on a class member, such as `_v_count`, makes that member private. `protected` is a separate modifier. See [Classes](Classes#member-access).

## Where variables live

| Location | Lifecycle | Example |
| --- | --- | --- |
| Local | One binding per execution of its declaration. It is visible within its lexical scope after declaration | `int64 v_total = 0;` inside `main` |
| Parameter | A new binding for each call. Value parameters receive a copy. Weak parameters observe the caller's object | `int64 v_amount` or `Note w_note` in a parameter list |
| Iteration binding | Holds the current value copy or weak observation for an iteration | `for (int64 v_score in s_scores)` |
| Instance field | Each object has its own fields. An embedded field owns a child | `int64 v_count;` inside a class |
| Static field | Accessed through its declaring class and shared by calls. Static roots initialize lazily and are cleaned up at shutdown | `static int64 v_reads = 0;` |
| Collection slot | Accessed through the collection. Its read, write, and ownership rules depend on the collection type | `s_scores[0]` or `s_prices["tea"]` |

A nested block can introduce locals. When it exits, its strong owners are destroyed and weak observations elsewhere expire. When writing successive loops inside one function, give their bindings distinct names.

## Which types can I declare?

Ordinary declarations use the implemented scalar types plus `string`. User-defined and parameterized types add to that set.

| Core type | Holds | Default | Example |
| --- | --- | --- | --- |
| `int8`, `int16`, `int32`, `int64` | Signed fixed-width whole numbers | `0` | `int64 v_stock = 42;` |
| `uint8`, `uint16`, `uint32`, `uint64` | Unsigned fixed-width whole numbers | `0` | `uint8 v_byte = 7;` |
| `float32` | 32-bit floating-point number | Zero | `float32 v_scale = 1.5;` |
| `float64` | 64-bit floating-point number | Zero | `float64 v_rate = 0.125;` |
| `bool` | Boolean value | `false` | `bool v_paid = true;` |
| `char4` | One Unicode scalar | Type default | `char4 v_mark = 'ế';` |
| `string` | Immutable UTF-8 text | Empty string | `string v_title = "Đơn hàng";` |

Integer arithmetic on the fixed-width types is checked. There is no automatic numeric promotion.

| Other type family | Use |
| --- | --- |
| `T?` | Nullable value, such as `int64?`, `string?`, or `Point?` |
| Struct | Named composite value copied on assignment, argument passing, and return |
| Enum or flags | Named choices or combinable flags |
| Class or interface | Managed object or interface view. The binding supplies the ownership semantics |
| `List<T>`, `Map<K, V>`, `Set<T>` | Managed collections with their own value, weak, and embedded entry forms |
| Callable alias | A callable signature for functions, closures, or bound methods |
| `void` | Function result with no value |

Integer widths used to declare an enum representation and types accepted by C interop have their own rules. See the [repository syntax reference](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md).

## Defaults, null, and explicit conversion

A declaration without an initializer applies its type default where allowed. Nullable values start absent. Zero, false, and an empty string are present values when assigned to nullable slots. Use `??` to supply a fallback only when the left side is null.

Converting between declared numeric types may require an explicit method. Checked `try...` conversion methods return null on failure. Strict methods throw `ConversionError` when the conversion cannot represent the input under its rules.

```meo
import std.console { print };
void main() {
    int64 v_count;
    bool v_paid;
    string v_note;
    int64? v_discount;

    print(v_count);
    print(v_paid);
    print(v_note == "");
    print(v_discount ?? 5);
    v_discount = 0;
    print(v_discount ?? 5);
    v_count = v_count + 7;
    float64 v_measurement = v_count.toFloat64();
    print(v_measurement / 2.0);
}
```

Expected output

```text
0
false
true
5
0
3.5
```

## Casts and explicit conversions

A cast changes the type through which you view an object. An explicit numeric conversion computes a value of another type. Neither changes the declared type of an existing variable. Store the result in a compatible variable or use it directly in an expression.

| Goal | Meo syntax | Result |
| --- | --- | --- |
| Convert an integer to floating point | `v_count.toFloat64()` | A `float64`. Very large integers can lose precision |
| Convert a float to an integer | `v_measurement.toInt64()` | An `int64`, truncated toward zero. Invalid input throws `ConversionError` |
| Try a float-to-integer conversion | `v_measurement.tryToInt64()` | An `int64?`. Invalid input returns null |
| Parse a numeric string | `v_text.parseInt64()` or `v_text.tryParseInt64()` | An `int64` or `int64?`. Invalid input throws or returns null, respectively |
| Test an object's runtime type | `w_animal is Dog` | A Boolean. A supported guarded branch can narrow the weak view |
| Try an object cast | `w_animal as? Dog` | A weak `Dog` view or null when absent or incompatible |
| Require a compatible object cast | `w_animal as Dog` | A weak `Dog` view. An incompatible live object throws `InvalidCastException` |

### Convert numeric values and parse text

```meo
import std.console { print };
void main() {
    int64 v_count = 7;
    float64 v_measurement = v_count.toFloat64() / 2.0;
    print(v_measurement);
    print(v_measurement.toInt64());
    print((-3.5).toInt64());
    print(1.0e20.tryToInt64() == null);

    string v_input = "42";
    print(v_input.parseInt64());
    print("unknown".tryParseInt64() ?? 0);
}
```

Expected output

```text
3.5
3
-3
true
42
0
```

Use numeric conversion methods on numbers and parsing methods on text. When calling a method on an integer literal, parenthesize it, as in `(42).toFloat64()`. See the [numeric conversion contract](https://github.com/ngotrungdao/meo/blob/deepseek_work/docs/language/syntax.md#numeric-conversions).

### Cast a managed object reference

```meo
import std.console { print };
class Animal {}
class Dog extends Animal {
    string sound() { return "woof"; }
}
class Cat extends Animal {}

void main() {
    Dog s_pet = new Dog();
    Animal w_animal = s_pet;

    print(w_animal is Dog);
    Dog w_dog = w_animal as? Dog;
    print(w_dog?.sound() ?? "unavailable");

    Cat w_cat = w_animal as? Cat;
    print(w_cat == null);

    try {
        Cat w_required_cat = w_animal as Cat;
    } catch (InvalidCastException v_error) {
        print("incompatible cast");
    }
}
```

Expected output

```text
true
woof
true
incompatible cast
```

Assigning the derived object to a compatible base-typed weak variable requires no explicit cast. Casting back to the derived type gives another weak view of the same object. If the original owner goes out of scope, both views expire. See [Inheritance and Interfaces](Inheritance-and-Interfaces#runtime-type-tests-and-casts).

## Copying a value versus observing an object

After assigning one struct to another, changing the copy leaves the original intact. A weak class reference can see updates to the original object because both references access the same instance. Creating the observation does not extend its lifetime.

```meo
import std.console { print };
struct Position {
    int64 v_column;
}

class Counter {
    int64 v_total;
}

void main() {
    Position v_first = Position(2);
    Position v_copy = v_first;
    v_copy.v_column = 8;
    print(v_first.v_column);
    print(v_copy.v_column);

    Counter w_view;
    {
        Counter s_counter = new Counter();
        w_view = s_counter;
        s_counter.v_total = 9;
        print(w_view?.v_total ?? 0);
    }
    print(w_view == null);
}
```

Expected output

```text
2
8
9
true
```

See [Functions](Functions) for parameters and [Ownership and Memory Safety](Ownership-and-Memory-Safety) for cleanup.

## Common mistakes

Assigning `null` to an `int64` fails type checking. Declare an `int64?` when absence is a valid state, and unwrap it with a fallback when a function requires an `int64`.

## Recommended usage

Use names that describe the value and keep the ownership prefix consistent with the binding's job.

## Exercises

Declare a quantity in each of the three naming languages. Then write a nullable discount and test the difference between an absent discount and a discount of zero.

## Summary

Type determines what a variable holds. Scope determines where it can be used. Ownership determines what happens when the owning scope exits.
