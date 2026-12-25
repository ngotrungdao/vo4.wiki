# Chapter 33 · Ownership in Collections

[Previous chapter](Chapter-32-Embedded-Objects) · [Course contents](Tutorial) · [Next chapter](Chapter-34-Passing-Objects-to-Functions)

## Introduction

Collection entries can copy values, observe live objects, or own fresh children.

## Syntax

```meo
List<weak Note> s_seen = new List<weak Note>();
Map<string, embed Note> s_owned = new Map<string, embed Note>();
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
class Inventory {
    static List<string> s_products = new List<string>();
    static Map<string, int64> s_prices = new Map<string, int64>();
    static Set<string> s_categories = new Set<string>();

    static void addTea() {
        Inventory.s_products.add("tea");
        Inventory.s_prices["tea"] = 12;
        Inventory.s_categories.add("drinks");
    }
}

class Product {
    string v_name;
    constructor(string v_name) { this.v_name = v_name; }
}

class Catalog<T : object> {
    static Map<string, embed T> s_products = new Map<string, embed T>();
    static List<weak T> s_featured = new List<weak T>();
    static Set<embed T> s_samples = new Set<embed T>();
    static Set<weak T> s_observers = new Set<weak T>();
}

int64 productCount<T : object>(Map<string, embed T> w_products) {
    return w_products?.count() ?? 0;
}

class CollectionStats {
    static int64 observerCount<T : object>(Set<weak T> w_observers) {
        return w_observers?.count() ?? 0;
    }
}

void main() {
    Inventory.addTea();
    for (string v_product in Inventory.s_products) {
        print(`${v_product}: ${Inventory.s_prices[v_product] ?? 0}`);
    }
    print(Inventory.s_categories.contains("drinks"));
    Catalog<Product>.s_products.insert("coffee", new Product("coffee"));
    Product w_coffee = Catalog<Product>.s_products["coffee"];
    Catalog<Product>.s_featured.add(w_coffee);
    Catalog<Product>.s_samples.add(new Product("sample"));
    Catalog<Product>.s_observers.add(w_coffee);
    print(`${w_coffee?.v_name ?? ""}: ${Catalog<Product>.s_featured.count() == 1 && Catalog<Product>.s_samples.count() == 1}`);
    print(`Counts: ${productCount(Catalog<Product>.s_products)}, ${CollectionStats.observerCount<Product>(Catalog<Product>.s_observers)}`);
    Catalog<Product>.s_products.remove("coffee");
    print(`Removed observation: ${w_coffee == null && Catalog<Product>.s_observers.isEmpty() && Catalog<Product>.s_featured.isEmpty()}`);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
tea: 12
true
coffee: true
Counts: 1, 1
Removed observation: true
```

## Behavior and semantics

Removing the embedded product invalidates the saved weak view and removes weak collection entries.

## Rules and restrictions

Weak entries auto-remove when their target expires. Embedded removal destroys the child. Removing a weak entry only ends that observation.

## Advanced example

Continue with [the extended examples and rules](Collections-by-Example). Observe an embedded map value in both a weak set and a weak-value map. Removing the embedded entry should auto-remove both observations. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/91_static_collections).

## Common mistakes

Adding null to a weak list or set faults. A compatibility removeExpired call normally finds zero expired entries.

## Recommended usage

Choose the element form before writing mutation code so the destruction behavior is clear.

## Exercises

1. Observe the same owned note through a list and a set, then remove the owner.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

An entry’s type controls whether removal releases a value, a handle, or an owned subtree.
