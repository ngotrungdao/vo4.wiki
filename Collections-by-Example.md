# Collections by Example

[Home](Home) · [Tutorial](Tutorial) · [Language Reference](Language-Reference)

Each example is a separate program. Use the method tables in the [Language Reference](Language-Reference#collections) to look up a method, or run the examples below to see how the operations affect the collection.

- **List** keeps an ordered sequence and permits duplicates.
- **Map** associates each unique key with a value or object.
- **Set** keeps unique elements and supports membership tests and set operations.

Collections are managed objects. A local declared with `s_` owns its collection. Value entries hold values, weak entries observe existing objects, and embedded entries own freshly constructed objects.

## List of values

Use `add` to append, `insertAt` to insert before a zero-based position, and `replaceAt` or index assignment to update an existing slot. `reserve` guarantees at least the requested capacity without increasing `count()`. `join` works on string lists. Run this to see the difference between removing at an index, removing the first match, and removing every match. See the [list method samples](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples).

```meo
import std.console { print };
void main() {
    List<string> s_names = new List<string>();
    print(s_names.isEmpty());
    s_names.reserve(16);
    print(s_names.capacity() >= 16);
    print(s_names.count());

    s_names.add("Bình");
    s_names.add("Đào");
    s_names.insertAt(1, "An");
    s_names.add("Bình");
    print(s_names.join(", "));
    print(s_names.contains("An"));
    print(s_names.indexOf("Bình"));
    print(s_names.lastIndexOf("Bình"));
    print(s_names.indexOf("Mai"));

    s_names.replaceAt(2, "Chi");
    s_names[1] = "An";
    print(s_names[2]);
    for (string v_name in s_names) {
        print(v_name);
    }

    s_names.removeAt(1);
    print(s_names.remove("Chi"));
    print(s_names.removeAll("Bình"));
    print(s_names.count());

    s_names.add("Mai");
    s_names.clear();
    print(s_names.isEmpty());
}
```

Expected output

```text
true
true
0
Bình, An, Đào, Bình
true
0
3
-1
Chi
Bình
An
Chi
Bình
true
2
0
true
```

## Weak and embedded lists

A weak list takes an existing object. When the owner goes out of scope, Meo removes the entry automatically and later indices shift. `removeExpired()` is retained for compatibility and returns zero after automatic cleanup. Embedded lists take a fresh `new` expression for each addition, insertion, or replacement. Removing or replacing an embedded entry expires its observers. Object searches use identity. Adapted from the [weak list tests](https://github.com/ngotrungdao/meo/blob/deepseek_work/tests/fixtures/weak_lists.meo) and [embedded list sample](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/30_embedded_list_insert).

```meo
import std.console { print };
class Note {
    string v_title;
    constructor(string v_title) { this.v_title = v_title; }
}

void main() {
    List<weak Note> s_observed = new List<weak Note>();
    {
        Note s_note = new Note("borrowed");
        s_observed.add(s_note);
        print(s_observed[0]?.v_title);
        print(s_observed.indexOf(s_note));
    }
    print(s_observed.count());
    print(s_observed.isEmpty());
    print(s_observed.removeExpired());

    List<embed Note> s_owned = new List<embed Note>();
    s_owned.add(new Note("first"));
    s_owned.insertAt(0, new Note("front"));
    Note w_old = s_owned[1];
    s_owned.replaceAt(1, new Note("replacement"));
    print(w_old == null);
    for (Note w_note in s_owned) {
        print(w_note?.v_title);
    }
    s_owned.removeAt(0);
    print(s_owned[0]?.v_title);
}
```

Expected output

```text
borrowed
0
0
true
0
true
front
replacement
replacement
```

## Value map

Use `insert` when a key must be new. A duplicate key faults. Index assignment inserts a new key or updates an existing one. Missing lookups yield null, and `containsKey` tests whether an entry exists. Iterate with one binding for keys or two for key-value pairs. Entries retain insertion order when an existing value is updated. Adapted from the [value map](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/38_value_maps) and [pair iteration](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/41_map_pair_iteration) samples.

```meo
import std.console { print };
void main() {
    Map<string, int64> s_scores = new Map<string, int64>();
    print(s_scores.isEmpty());
    s_scores.insert("Bình", 7);
    s_scores["An"] = 9;
    s_scores["Bình"] = 8;

    print(s_scores.count());
    print(s_scores.containsKey("Bình"));
    print(s_scores["Mai"] ?? 0);
    for (string v_name in s_scores) {
        print(v_name);
    }
    for (string v_player, int64 v_score in s_scores) {
        print(`${v_player}: ${v_score}`);
    }

    print(s_scores.remove("Mai"));
    print(s_scores.remove("An"));
    s_scores.clear();
    print(s_scores.isEmpty());
}
```

Expected output

```text
true
2
true
0
Bình
An
Bình: 8
An: 9
false
true
true
```

## Weak and embedded maps

When a weak value expires, Meo automatically removes its entry. The key then reports as missing and `removeExpired()` returns zero. In an embedded map, `insert(key, new ...)` requires an absent key and `replace(key, new ...)` requires an existing key. Replacement destroys the old child. Adapted from the [weak map](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/39_weak_maps) and [embedded map](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/40_embedded_maps) samples.

```meo
import std.console { print };
class Note {
    string v_title;
    constructor(string v_title) { this.v_title = v_title; }
}

void main() {
    Map<string, weak Note> s_observed = new Map<string, weak Note>();
    {
        Note s_note = new Note("borrowed");
        s_observed.insert("note", s_note);
        print(s_observed["note"]?.v_title);
    }
    print(s_observed.containsKey("note"));
    print(s_observed["note"] == null);
    print(s_observed.removeExpired());
    print(s_observed.containsKey("note"));

    Map<string, embed Note> s_owned = new Map<string, embed Note>();
    s_owned.insert("note", new Note("first"));
    Note w_old = s_owned["note"];
    s_owned.replace("note", new Note("second"));
    print(w_old == null);
    for (string v_key, Note w_note in s_owned) {
        print(`${v_key}: ${w_note?.v_title}`);
    }
    print(s_owned.remove("note"));
}
```

Expected output

```text
borrowed
false
true
0
false
true
note: second
true
```

## Set membership and set operations

Use `add`, `contains`, and `remove` to work with individual elements. The three operations write to a destination set. Union includes either input, intersection includes common elements, and difference keeps elements of the receiver that are absent from the other input. Each operation replaces the contents of the destination, which can also be an input. This example uses a separate destination so you can compare all three results using the same inputs. Adapted from the [set tests](https://github.com/ngotrungdao/meo/blob/deepseek_work/tests/fixtures/sets.meo).

```meo
import std.console { print };
void main() {
    Set<string> s_left = new Set<string>();
    Set<string> s_right = new Set<string>();
    Set<string> s_result = new Set<string>();

    print(s_left.isEmpty());
    print(s_left.add("Bình"));
    print(s_left.add("Bình"));
    s_left.add("An");
    s_right.add("An");
    s_right.add("Đào");
    print(s_left.count());
    print(s_left.contains("An"));

    s_left.union(s_right, s_result);
    print("union");
    for (string v_union_member in s_result) { print(v_union_member); }

    s_left.intersection(s_right, s_result);
    print("intersection");
    for (string v_shared_member in s_result) { print(v_shared_member); }

    s_left.difference(s_right, s_result);
    print("difference");
    for (string v_left_only_member in s_result) { print(v_left_only_member); }

    print(s_result.remove("Bình"));
    print(s_result.remove("Bình"));
    s_left.clear();
    print(s_left.isEmpty());
}
```

Expected output

```text
true
true
false
2
true
union
Bình
An
Đào
intersection
An
difference
Bình
true
false
true
```

## More collection forms

- [Static collections](https://github.com/ngotrungdao/meo/blob/deepseek_work/examples/91_static_collections/main.meo) shows static roots, owning sets, weak sets, and automatic cleanup when an observed object is removed.
- [Nullable collections](https://github.com/ngotrungdao/meo/blob/deepseek_work/examples/92_nullable_collections/main.meo) shows null value keys, set elements, and list entries.
- [Weak-key maps](https://github.com/ngotrungdao/meo/blob/deepseek_work/tests/fixtures/dual_weak_maps.meo) demonstrates identity keys and maps with both weak keys and weak values.

## Common mistakes

Explicit structural edits while iterating a collection can fault. A removed or expired list entry can also shift the indexes of later entries.

## Recommended usage

When filtering a collection, collect the entries to remove during iteration and apply the edits afterward.

## Exercises

Deduplicate the names in a list using a set, then count deliveries by product with a map. Check how duplicate inputs affect both results.

## Summary

Lists keep ordered positions, maps associate keys with values, and sets track unique members. Weak entries observe live objects and embedded entries own children.
