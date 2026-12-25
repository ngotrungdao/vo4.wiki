# Classes

[Language Reference](Language-Reference) · [Functions](Functions) · [Inheritance and Interfaces](Inheritance-and-Interfaces)

A class defines the shape and behavior of a managed object. Fields hold state, methods operate on that state, and a constructor initializes a new instance. Each `new` creates an object with its own identity and instance fields.

## Declare and instantiate a class

```meo
import std.console { print };
class Account {
    int64 _v_balance;

    constructor(int64 v_opening_balance) {
        this._v_balance = v_opening_balance;
    }

    void deposit(int64 v_amount) {
        if (v_amount > 0) {
            this?._v_balance = (this?._v_balance ?? 0) + v_amount;
        }
    }

    int64 balance() {
        return this?._v_balance ?? 0;
    }
}

void main() {
    Account s_first = new Account(10);
    Account s_second = new Account(20);
    s_first.deposit(5);
    print(s_first.balance());
    print(s_second.balance());
}
```

Expected output

```text
15
20
```

The two declarations construct independent accounts. Each call uses its own receiver. `_v_balance` is private, so callers use `deposit` and `balance` to change or inspect it.

## Fields and methods

| Member | Declaration example | Access |
| --- | --- | --- |
| Value field | `int64 v_amount;` | Holds a value per instance |
| Weak field | `Account w_peer;` | Observes another instance while it lives |
| Embedded field | `Account e_child;` | Owns a separately allocated child |
| Instance method | `int64 balance() { ... }` | Called with a receiver |
| Static field | `static int64 v_reads = 0;` | Access through the class name |
| Static method | `static int64 reads() { ... }` | Called through the class name without an instance receiver |

Value fields start at their type defaults. A weak field starts absent. An embedded field starts empty and can receive a fresh child through a constructor expression. Replacing or clearing an embedded field destroys its previous child. A static field may also own a strong root with `static Node s_root = new Node();`. That root is isolate-local, initializes lazily, cannot be reassigned, and is destroyed at isolate shutdown. Instance object fields remain weak or embedded. See [Ownership and Memory Safety](Ownership-and-Memory-Safety).

## Member access

| Visibility | How to declare it | Who can access it |
| --- | --- | --- |
| Ordinary | `int64 v_amount;` or `int64 amount() { ... }` | Code with access to the type and receiver |
| Private | `int64 _v_amount;` or `int64 _amount() { ... }` | The declaring class |
| Protected | `protected int64 v_amount;` | The declaring class and subclasses |

An underscore is part of the name. `protected` uses an ordinary member name, for example `protected int64 v_count;`. Module visibility is separate: export a top-level class with `public class` when other modules need to reference it.

## Constructors and the receiver

A constructor has the form `constructor(parameters) { ... }` and has no result type. A class can declare one constructor. If it declares none, `new ClassName()` applies default initialization, including eligible base initialization. A class constructor uses `this.member`; it can initialize fields but cannot publish `this` as a weak reference or call ordinary instance methods on the partially initialized object. A derived constructor initializes its base first. See [Base constructors](Inheritance-and-Interfaces#base-constructors).

An ordinary instance method uses `this?.member`, because its receiver is weak. The compiler can sometimes prove the receiver is still alive and permit a direct value result. After calls or potentially invalidating operations, use a null fallback where an ordinary value is required.

| Receiver expression | Field | Call |
| --- | --- | --- |
| Strong local `s_account` | `s_account.v_label` | `s_account.balance()` |
| Weak view `w_account` | `w_account?.v_label` | `w_account?.balance()` |
| Embedded child `s_holder.e_account` | `s_holder.e_account?.v_label` | `s_holder.e_account?.balance()` |

When a weak receiver is absent, a value-returning call through `?.` yields null and a void call is skipped. The compiler also rechecks availability after evaluating call arguments.

## Static members

A static field belongs to the class. It can keep a count across calls without requiring any instance. Static methods use the class name to access static fields.

```meo
import std.console { print };
class Registry {
    static int64 v_reads = 0;

    static int64 next_read() {
        Registry.v_reads = Registry.v_reads + 1;
        return Registry.v_reads;
    }
}

void main() {
    print(Registry.next_read());
    print(Registry.next_read());
    print(Registry.v_reads);
}
```

Expected output

```text
1
2
2
```

See the [static members sample](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/51_static_members) for a static strong owner and the [object-oriented worked examples](Object-Oriented-Programming) for private fields, constructors, and weak aliases.

## Class or struct?

Choose a class when multiple views need to observe one object, or when the type needs inheritance or interface dispatch. Choose a struct when assignment should copy a value, as with a position or measurement. Structs can have fields, a constructor, and methods, and use `this.` in methods. See [Copying a value versus observing an object](Variables-and-Types#copying-a-value-versus-observing-an-object).

## Common mistakes

Using `this.` inside an ordinary instance method fails receiver checks. Use `this?.` there and `this.` during construction.

## Recommended usage

Put required initialization in the constructor and keep fields private when callers should change them through methods.

## Exercises

Add a withdrawal method to `Account` and verify two instances still keep independent balances.

## Summary

A class groups behavior and per-instance state. A strong binding owns a newly constructed instance, and weak views expire when its owner releases it.
