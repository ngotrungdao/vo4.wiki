# VO4 Language Tutorial

[Home](Home) · [Language Reference](Language-Reference)

Learn VO4 by writing small programs, then follow the reference links for detailed rules. The course follows ten parts. Chapters with runnable examples describe the current compiler. Topics marked **planned** link to the design roadmap.

## Part I · Getting Started

| Chapter | What you learn |
| --- | --- |
| 1–3. Introduction, installation, and Hello World | [Getting Started](Getting-Started) introduces VO4, builds the compiler, and runs a first program. |
| 4–5. Program structure and basic syntax | [Getting Started](Getting-Started#program-structure-and-basic-syntax) explains entry points, statements, expressions, blocks, and comments. [Variables and Types](Variables-and-Types#declare-initialize-assign-and-read) shows naming in English, Japanese, and Vietnamese. |

## Part II · Language Fundamentals

| Chapter | What you learn |
| --- | --- |
| 6–7. Variables and primitive types | [Variables and Types](Variables-and-Types) explains declarations, defaults, scope, and the five core built-in value types. Named constant declarations are planned. |
| 8–9. Strings and nullable values | [Strings, Enums, and Structs](Strings-Enums-and-Structs#strings) introduces UTF-8 text and interpolation. [Variables and Types](Variables-and-Types#defaults-null-and-explicit-conversion) covers absence and fallback values. |
| 10–11. Operators and type conversions | [Control Flow and Operators](Control-Flow-and-Operators) covers `+`, `-`, `x`, and `:`. [Casts and explicit conversions](Variables-and-Types#casts-and-explicit-conversions) explains numeric conversion and object casts. |
| 12–13. Conditional statements and loops | [Control Flow and Operators](Control-Flow-and-Operators#choose-a-branch-with-if-else-if-and-else) covers branching, short-circuit evaluation, and loops. |
| 14–15. Functions, scope, and lifetime | [Functions](Functions) covers parameters, results, and overloads. [Ownership and Memory Safety](Ownership-and-Memory-Safety) covers the lifetime of managed objects. |

## Part III · Data Structures

| Chapter | What you learn |
| --- | --- |
| 16. Arrays | **Planned** for ordinary VO4 source. Use lists for indexed sequences in current programs. |
| 17–19. Lists, sets, and maps | [Collections by Example](Collections-by-Example) demonstrates every collection method, including weak and embedded entries. |
| 20–21. Enumerations and structs | [Strings, Enums, and Structs](Strings-Enums-and-Structs#enumerations) covers named choices, switches, struct copying, and mutating methods. |

## Part IV · Object-Oriented Programming

| Chapter | What you learn |
| --- | --- |
| 22–26. Classes, fields, methods, constructors, and encapsulation | [Classes](Classes) introduces ownership at construction and covers instance and static members and visibility. |
| 27. Composition | [Ownership and Memory Safety](Ownership-and-Memory-Safety#what-happens-when-an-embedded-object-is-removed) shows a parent owning an embedded child. |
| 28. Inheritance, abstraction, and polymorphism | [Inheritance and Interfaces](Inheritance-and-Interfaces) covers base constructors, overrides, abstract classes, and interface dispatch. |

## Part V · Memory Management

| Chapter | What you learn |
| --- | --- |
| 29–32. Memory model and strong, weak, and embedded bindings | [Ownership and Memory Safety](Ownership-and-Memory-Safety#what-the-compiler-enforces) explains ownership and what happens when observers expire. |
| 33–34. Collections and calls | [Collections by Example](Collections-by-Example) shows ownership inside collections. [Functions](Functions#value-and-weak-parameters) explains weak parameters and results. |
| 35–36. Destruction and memory safety | [Ownership and Memory Safety](Ownership-and-Memory-Safety#how-generated-c-keeps-cleanup-safe) explains cleanup on exit, invalidation, and verification. |

## Part VI · Advanced Language Features

| Chapter | What you learn |
| --- | --- |
| 37–40. Closures, generics, exceptions, modules, and packages | [Advanced Language Features](Advanced-Language-Features) introduces callbacks, generic constraints, exception handling, and organizing code across files and packages. |

## Part VII · Concurrency and Asynchronous Programming

Chapters 41–45 are **planned**. Tasks and explicit async blocks, atomic blocks, isolates, and channels are design topics. See the [concurrency design](https://github.com/ngotrungdao/vo4/blob/main/docs/design/concurrency.md) and [implementation roadmap](https://github.com/ngotrungdao/vo4/blob/main/docs/roadmap.md). Current built-in file and console examples use synchronous operations.

## Part VIII · Native Interoperability

Chapters 46–47 introduce external C declarations, native lifetime boundaries, and the C compilation pipeline. Start with [Native Interoperability and Development](Native-Interoperability-and-Development).

## Part IX · Software Development

Chapters 48–49 cover diagnostic triage, focused tests, generated C inspection, and allocation costs. See [Testing and debugging](Native-Interoperability-and-Development#testing-and-debugging) and [Performance](Native-Interoperability-and-Development#performance).

## Part X · Practical Projects

Chapter 50 provides [project exercises](Practical-Projects) for a calculator, contacts, file processing, inventory, and native C integration.

## Reference documentation

| Resource | Use it to find |
| --- | --- |
| [Language Reference](Language-Reference) | Language rules and method tables for strings and collections |
| [Syntax and built-in APIs](https://github.com/ngotrungdao/vo4/blob/main/docs/design/syntax.md) | Detailed syntax decisions, conversions, built-in APIs, and platform-specific contracts |
| [Master design specification](https://github.com/ngotrungdao/vo4/blob/main/docs/design/master-specification.md) | Broader language design and rationale |
| [Ownership design](https://github.com/ngotrungdao/vo4/blob/main/docs/design/ownership.md) | Memory model, ownership, and cleanup rules |
| [Compiler architecture](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/compiler.md) | Compiler phases and code generation |
| [Runtime architecture](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/runtime.md) | Runtime memory design and verification |
