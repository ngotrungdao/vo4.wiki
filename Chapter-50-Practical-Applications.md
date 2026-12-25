# Chapter 50 · Practical Applications

[Previous chapter](Chapter-49-Performance) · [Course contents](Tutorial)

## Introduction

A practical program combines validation, collections, functions, and error reporting.

## Syntax

```text
try { process_delivery(...); } catch (InvalidQuantity v_error) { ... }
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
struct Delivery {
    string v_product;
    int64 v_quantity;
}

exception InvalidDelivery {
    int64 v_quantity;
}

int64 checkedQuantity(int64 v_quantity) {
    if (v_quantity < 0) {
        throw InvalidDelivery(v_quantity);
    }
    return v_quantity;
}

void main() {
    List<Delivery> s_deliveries = new List<Delivery>();
    s_deliveries.add(Delivery("tea", 2));
    s_deliveries.add(Delivery("coffee", 5));
    s_deliveries.add(Delivery("tea", 1));

    Map<string, int64> s_stock = new Map<string, int64>();
    for (Delivery v_delivery in s_deliveries) {
        int64 v_previous = s_stock[v_delivery.v_product] ?? 0;
        s_stock[v_delivery.v_product] = v_previous + checkedQuantity(v_delivery.v_quantity);
    }

    Set<string> s_reorder = new Set<string>();
    print("Stock:");
    for (string v_product, int64 v_quantity in s_stock) {
        print(v_product);
        print(v_quantity);
        if (v_quantity <= 3) {
            s_reorder.add(v_product);
        }
    }
    print("Reorder:");
    for (string v_reorderProduct in s_reorder) {
        print(v_reorderProduct);
    }

    try {
        checkedQuantity(-1);
    } catch (InvalidDelivery v_error) {
        print("Rejected delivery:");
        print(v_error.v_quantity);
    }
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\meo.exe .\lesson.meo
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
Stock:
tea
3
coffee
5
Reorder:
tea
Rejected delivery:
-1
```

## Behavior and semantics

The inventory example accumulates valid deliveries and catches a rejected quantity.

## Rules and restrictions

Keep validation and data updates in functions with clear responsibilities. Test both routine and invalid input.

## Advanced example

Continue with [the extended examples and rules](Practical-Projects). Add command-line arguments or synchronous file input to the inventory report. Keep the delivery validation testable with a fixed list of records. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/59_inventory_report).

## Common mistakes

Updating inventory before validating a delivery can leave partial state after rejection.

## Recommended usage

Write a small accepted input and a small rejected input before extending the application.

## Exercises

1. Add one product and one rejected delivery, then verify the final inventory and reorder report.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

A complete application connects input, domain operations, error handling, and observable tests.
