# Inheritance and Interfaces

[Language Reference](Language-Reference) · [Classes](Classes) · [Object-oriented worked examples](Object-Oriented-Programming)

Inheritance lets a class extend another class. The **base class** supplies common state and behavior. The **derived class** can add fields and methods and override virtual behavior. An **interface** defines callable requirements that multiple classes can implement.

## Declare a derived class

The declaration form is `class Derived extends Base { ... }`. A class has at most one direct base class. Ordinary and protected members remain available through their inherited names, subject to access rules. An underscore-prefixed base member remains private to its declaring class. An inherited member name can be reused only where a valid override is allowed.

A base-typed weak variable or parameter can observe a derived instance. Its declared type controls the members available at the call site. Virtual calls select the override using the live instance's concrete type. The base view and derived view refer to the same object.

## Base constructors

A derived constructor calls the base constructor with `super(arguments);` as its first statement. Arguments may use derived constructor parameters. If the base can be constructed without arguments, the compiler can supply an omitted zero-argument call. A base constructor requiring arguments needs an explicit call.

## Virtual dispatch and override rules

| Base declaration | Derived declaration | Behavior |
| --- | --- | --- |
| `string describe() { ... }` | Inherited as declared | Ordinary methods use static dispatch |
| `virtual string describe() { ... }` | `override string describe() { ... }` | The most-derived override runs |
| `protected virtual string describe() { ... }` | `protected override string describe() { ... }` | Same dispatch with protected visibility |
| `abstract string describe();` | `override string describe() { ... }` | A concrete descendant supplies the implementation |

An override must match the base method's return type, parameter types, and visibility. A private method cannot be virtual. To reuse shared instance state, a base class can expose a protected field or method.

```meo
import std.console { print };
class Item {
    protected string v_name;

    constructor(string v_name) {
        this.v_name = v_name;
    }

    string name() { return this?.v_name ?? ""; }

    virtual string label() { return "item"; }
}

class Book extends Item {
    int64 _v_pages;

    constructor(string v_name, int64 v_pages) {
        super(v_name);
        this._v_pages = v_pages;
    }

    override string label() {
        return `${this?.v_name}: ${this?._v_pages} pages`;
    }
}

void main() {
    Book s_book = new Book("Meo Guide", 120);
    Item w_item = s_book;
    print(w_item?.name());
    print(w_item?.label());
}
```

Expected output

```text
Meo Guide
Meo Guide: 120 pages
```

## Abstract classes

Declare `abstract class` when the base supplies shared state or behavior and construction should happen through concrete descendants. It can have fields, a constructor, implemented methods, and bodyless `abstract` methods. An abstract method is implicitly virtual. Concrete descendants must provide an override for each inherited abstract requirement that still lacks an implementation. See the [two-subclass abstract example](Object-Oriented-Programming#abstract-class-with-shared-behavior).

## Interfaces

Declare signatures with `interface Name { Result method(...); }`. A class declares conformance explicitly with `implements` after its optional `extends` clause. It may list multiple interfaces separated by commas. A matching public implementation can come from the class or its base. An ordinary class method can satisfy an interface signature. Use `override` when the class method also replaces a virtual or abstract base method.

An interface-typed variable or parameter uses `w_`. Calls through it use `?.` and dispatch to the concrete implementation. The view expires when the owner destroys the object.

```meo
import std.console { print };
interface Renderable {
    string render();
}

abstract class Document implements Renderable {
    protected string v_title;

    constructor(string v_title) {
        this.v_title = v_title;
    }

    abstract string render();
}

class Report extends Document {
    constructor(string v_title) { super(v_title); }

    override string render() {
        return `Report: ${this?.v_title}`;
    }
}

class Separator implements Renderable {
    string render() { return "---"; }
}

void print_item(Renderable w_item) {
    print(w_item?.render() ?? "unavailable");
}

void main() {
    Report s_report = new Report("Inventory");
    Separator s_separator = new Separator();
    print_item(s_report);
    print_item(s_separator);
    print_item(null);
}
```

Expected output

```text
Report: Inventory
---
unavailable
```

## Runtime type tests and casts

Use `is Type` when a base view may refer to a more specific class. In a supported guarded branch, the compiler can narrow the weak reference to the tested type. `as? Type` returns a weak view or null when the target is absent or incompatible. An incompatible checked `as Type` cast raises `InvalidCastException`. Casts keep the original ownership and the resulting views can still expire. See the [object-casts sample](https://github.com/ngotrungdao/meo/blob/deepseek_work/examples/83_object_casts/main.meo).

For parameterized hierarchies, see [generic inheritance](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/72_generic_inheritance), [abstract generic classes](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/73_abstract_generic_classes), and [generic interfaces](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/71_generic_interfaces).

## Common mistakes

A base constructor that requires arguments needs an explicit `super(...)` first in the derived constructor. Replacing a virtual or abstract method requires `override` and a matching signature.

## Recommended usage

Use an interface for shared behavior across unrelated classes. Use a base class when descendants also share state or implementation.

## Exercises

Add a second concrete `Document` subclass, then pass each subclass and a `Separator` to `print_item`.

## Summary

A class extends one base class and can implement multiple interfaces. A base or interface view observes the same object and uses its virtual or interface dispatch.
