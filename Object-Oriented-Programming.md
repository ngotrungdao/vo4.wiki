# Classes, Inheritance, and Interfaces

[Home](Home) · [Tutorial](Tutorial) · [Language Reference](Language-Reference)

Each example is a separate program. Save it as a UTF-8 `.meo` file and compile it as shown in the [Tutorial](Tutorial).

See [Classes](Classes) for declaration and member rules and [Inheritance and Interfaces](Inheritance-and-Interfaces) for constructor chaining, overrides, and casts.

## Class with a constructor, private fields, and methods

The constructor initializes the fields through `this.`. After construction, class methods use `this?.` to read and write them. The caller uses `s_dog.describe()` because `s_dog` owns the object. The weak alias uses `?.` and expires at the end of the block. Adapted from the [class methods](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/09_class_methods) and [constructors](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/10_constructors) samples.

```meo
import std.console { print };
class Dog {
    string _v_name;
    int64 _v_age;

    constructor(string v_name, int64 v_age) {
        this._v_name = v_name;
        this._v_age = v_age;
    }

    void birthday() {
        this?._v_age = (this?._v_age ?? 0) + 1;
    }

    string describe() {
        return `${this?._v_name} is ${this?._v_age}`;
    }
}

void main() {
    Dog w_dog;
    {
        Dog s_dog = new Dog("Mực", 3);
        w_dog = s_dog;
        print(s_dog.describe());
        w_dog?.birthday();
        print(s_dog.describe());
    }
    print(w_dog?.describe() ?? "expired");
}
```

Expected output

```text
Mực is 3
Mực is 4
expired
```

## Inheritance and virtual dispatch

A derived class uses `extends`. Call `super(...)` first to initialize the base part, then initialize derived fields. The base marks `describe` virtual and the derived class overrides it with a matching signature. Calling through an `Animal` reference still runs the `Dog` implementation. Adapted from the [inheritance](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/11_inheritance) and [virtual methods](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/12_virtual_methods) samples.

```meo
import std.console { print };
class Animal {
    protected string v_name;

    constructor(string v_name) { this.v_name = v_name; }

    string name() { return this?.v_name ?? ""; }

    virtual string describe() { return "animal"; }
}

class Dog extends Animal {
    int64 _v_age;

    constructor(string v_name, int64 v_age) {
        super(v_name);
        this._v_age = v_age;
    }

    override string describe() {
        return `${this?.v_name}, age ${this?._v_age}`;
    }
}

void main() {
    Dog s_dog = new Dog("Mực", 3);
    Animal w_animal = s_dog;
    print(s_dog.name());
    print(w_animal?.describe());
}
```

Expected output

```text
Mực
Mực, age 3
```

## Abstract class with shared behavior

An abstract base can hold state, define concrete methods, and require subclasses to implement methods. Here both subclasses inherit `describe()`, which calls their own `sound()`. Construct a concrete subclass such as `Dog` or `Cat`. Adapted from the [abstract classes and interfaces sample](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/13_abstract_interfaces).

```meo
import std.console { print };
abstract class Animal {
    protected string v_name;

    constructor(string v_name) { this.v_name = v_name; }

    abstract string sound();

    string describe() {
        return `${this?.v_name}: ${this?.sound()}`;
    }
}

class Dog extends Animal {
    constructor(string v_name) { super(v_name); }
    override string sound() { return "woof"; }
}

class Cat extends Animal {
    constructor(string v_name) { super(v_name); }
    override string sound() { return "meow"; }
}

void main() {
    Dog s_dog = new Dog("Mực");
    Cat s_cat = new Cat("Mimi");
    Animal w_pet = s_dog;
    print(w_pet?.describe());
    w_pet = s_cat;
    print(w_pet?.describe());
}
```

Expected output

```text
Mực: woof
Mimi: meow
```

## Interfaces and interface-typed parameters

An interface declares signatures. Classes declare conformance explicitly with `implements`, and a class can implement several interfaces. `announce` accepts a weak `Speaker` parameter, so it works with either implementation while the caller keeps ownership. Adapted from the [interface tests](https://github.com/ngotrungdao/meo/blob/deepseek_work/tests/fixtures/abstract_interfaces.meo).

```meo
import std.console { print };
interface Named {
    string name();
}

interface Speaker {
    string speak(string v_suffix);
}

class Dog implements Named, Speaker {
    string name() { return "Mực"; }

    string speak(string v_suffix) {
        return `woof${v_suffix}`;
    }
}

class Bell implements Speaker {
    string speak(string v_suffix) {
        return `ring${v_suffix}`;
    }
}

void announce(Speaker w_source) {
    print(w_source?.speak("!") ?? "silent");
}

void main() {
    Dog s_dog = new Dog();
    Bell s_bell = new Bell();
    Named w_named = s_dog;
    print(w_named?.name());
    announce(s_dog);
    announce(s_bell);
    announce(null);
}
```

Expected output

```text
Mực
woof!
ring!
silent
```
