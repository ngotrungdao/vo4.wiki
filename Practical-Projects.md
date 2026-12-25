# Practical Projects

[Tutorial](Tutorial) · [Language Reference](Language-Reference)

Build the projects in order or choose one that exercises a feature you want to learn. Each project has an observable result you can test.

| Project | Build | Check |
| --- | --- | --- |
| Command-line calculator | Accept two numbers and an operator. Parse with the nullable numeric APIs and branch on the operation. Start with [arithmetic examples](Control-Flow-and-Operators) and [process arguments](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/79_process_arguments). | `7 * 3` yields 21. A zero divisor gives a readable error instead of a runtime fault. |
| Contact manager | Model a contact as a struct and index records by name in a map. Add lookup, update, and removal. See [structs](Strings-Enums-and-Structs#structs) and [maps](Collections-by-Example#value-map). | Add two records, update one, and verify the other retains its original data. |
| File processing utility | Read text, transform it, and save it to a separate output path. Start with the [text-copy example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/88_text_copy). | Compare output with a fixture. Pass a missing source and verify the failure status. |
| Object-oriented inventory | Use classes for owned inventory items and an embedded map for storage. Use weak views to display selected items. Extend the [inventory example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/59_inventory_report). | Report quantities and verify that a selected weak view expires when its map entry is removed. |
| Native C integration | Compile a small C library, call it through matching external declarations, and add a handle with deterministic cleanup. Follow [Native Interoperability](Native-Interoperability-and-Development). | Confirm the return value and verify that an owned handle is released once. |

Task, isolate, and channel projects can use the concurrency chapters in [Part VII](Tutorial#part-vii--concurrency-and-asynchronous-programming). A native call can still block the worker that runs an isolate.
