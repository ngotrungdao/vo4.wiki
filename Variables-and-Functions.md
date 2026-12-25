# Variables and Functions

[Home](Home) · [Tutorial](Tutorial) · [Language Reference](Language-Reference)

For declaration rules, type defaults, and scope, see [Variables and Types](Variables-and-Types). For signatures and call rules, see [Functions](Functions).

## Variable names in three languages

Keep the Meo prefix and write the descriptive part in the language you use for the program. These three declarations can appear in the same UTF-8 file. Names are case-sensitive. Use underscores between words where helpful. A name cannot start with a digit. Multiplication uses `*`.

| Language | Quantity | Unit price | Total |
| --- | --- | --- | --- |
| Japanese | `v_個数` | `v_単価` | `v_合計` |
| English | `v_quantity` | `v_unit_price` | `v_total` |
| Vietnamese | `v_số_lượng` | `v_đơn_giá` | `v_tổng` |

Use `v_` for values, `s_` for a local that owns a managed object, `w_` for a reference that observes it, and `e_` for a field that owns an embedded child. A private member adds a leading underscore, such as `_v_total` or `_v_合計`.

Save each example in a separate UTF-8 `.meo` file and compile it as shown in the [Tutorial](Tutorial).

## Declare, assign, and read variables

Assign a new value using the existing name. A nullable variable can start without a value. Use `??` to choose what to print while it is empty.

```meo
import std.console { print };
void main() {
    int64 v_個数 = 2;
    int64 v_単価 = 15;
    int64 v_合計 = v_個数 * v_単価;

    int64 v_quantity = 2;
    int64 v_unit_price = 15;
    int64 v_total = v_quantity * v_unit_price;

    int64 v_số_lượng = 2;
    int64 v_đơn_giá = 15;
    int64 v_tổng = v_số_lượng * v_đơn_giá;

    print(`合計: ${v_合計}`);
    print(`Total: ${v_total}`);
    print(`Tổng: ${v_tổng}`);

    string v_customer = "Bình";
    bool v_paid = false;
    float64 v_rate = 0.5;
    int64? v_discount;
    v_quantity = v_quantity + 1;
    print(`${v_customer}: ${v_quantity}, ${v_paid}, ${v_rate}`);
    print(v_discount ?? 0);
    v_discount = 5;
    print(v_discount ?? 0);
}
```

Expected output

```text
合計: 30
Total: 30
Tổng: 30
Bình: 3, false, 0.5
0
5
```

## Positional arguments and return values

This adapts the [functions sample](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/02_functions). `tính_diện_tích` returns a `float64` that the caller can store or interpolate. `in_thông_tin` returns `void` and prints directly.

```meo
import std.console { print };
float64 tính_diện_tích(float64 v_dài, float64 v_rộng) {
    return v_dài * v_rộng;
}

void in_thông_tin(float64 v_dài, float64 v_rộng) {
    print(`${v_dài}cm x ${v_rộng}cm`);
}

void main() {
    in_thông_tin(12.5, 6.0);
    float64 v_area = tính_diện_tích(12.5, 6.0);
    print(`Area: ${v_area}cm²`);
}
```

Expected output

```text
12.5cm x 6cm
Area: 75cm²
```

## Overloads, named arguments, and recursion

This combines the two files from the [multiple-files sample](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/18_multiple_files) into one program. The two `tổng` overloads take different numbers of positional arguments. The braces declare named parameters, whose full names appear at the call site. `giai_thừa` calls itself until it reaches zero.

```meo
import std.console { print };
int64 tổng(int64 v_số) {
    return v_số;
}

int64 tổng(int64 v_a, int64 v_b) {
    return v_a + v_b;
}

string mô_tả({required int64 v_x, required int64 v_y}) {
    return `(${v_x}, ${v_y})`;
}

int64 giai_thừa(int64 v_n) {
    if (v_n == 0) { return 1; }
    return v_n * giai_thừa(v_n - 1);
}

void main() {
    print(tổng(4));
    print(tổng(4, 5));
    print(mô_tả(v_y = 20, v_x = 10));
    print(giai_thừa(5));
}
```

Expected output

```text
4
9
(10, 20)
120
```
