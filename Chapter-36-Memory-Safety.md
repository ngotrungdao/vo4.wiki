# Chapter 36 · Memory Safety

[Previous chapter](Chapter-35-Object-Destruction) · [Course contents](Tutorial) · [Next chapter](Chapter-37-Closures-and-Callbacks)

## Introduction

Compiler restrictions and generated runtime checks work together to avoid stale access and duplicate cleanup.

## Syntax

```meo
w_note?.v_title = compute_title(w_board);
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

Automatic collection cleanup removes tracked weak observations after their shared target is destroyed.

## Rules and restrictions

The emitter must revalidate weak targets after potentially invalidating calls and release temporaries on exit. Native code must respect its separate lifetime contracts.

## Advanced example

Continue with [the extended examples and rules](Ownership-and-Memory-Safety). Run the allocation-failure sweep and optional AddressSanitizer lane described in the reference. Compare their detection targets. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/91_static_collections).

## Common mistakes

A null check before a call gives no lifetime guarantee about a subsequent access.

## Recommended usage

Keep native contracts small and exercise compiler cleanup tests when changing lifetime behavior.

## Exercises

1. Review the example and identify every owner and observer. Then run the focused weak-reference tests from the repository.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Exclusive ownership handles destruction; weak revalidation handles safe observation.
