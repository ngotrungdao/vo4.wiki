# VO4 Language Tutorial

[English](Getting-Started) · [Español](es-Getting-Started) · [Tiếng Việt](vi-Getting-Started) · [Français](fr-Getting-Started) · [简体中文](zh-hans-Getting-Started) · [日本語](ja-Getting-Started) · [한국어](ko-Getting-Started) · [Русский](ru-Getting-Started) · [Deutsch](de-Getting-Started)

[Home](Home) · [Getting Started](Getting-Started) · [Language Reference](Language-Reference)

Follow the chapters in order or jump to a topic. Implemented chapters explain the syntax and behavior, supply a runnable program or workflow, and include restrictions, common mistakes, exercises, and a summary. Planned chapters are identified in the course outline.

## Part I · Getting Started

- [1. Introduction](Chapter-01-Introduction)
- [2. Installation](Chapter-02-Installation)
- [3. Hello World](Chapter-03-Hello-World)
- [4. Program Structure](Chapter-04-Program-Structure)
- [5. Basic Syntax](Chapter-05-Basic-Syntax)

## Part II · Language Fundamentals

- [6. Variables and Mutability](Chapter-06-Variables-and-Mutability)
- [7. Primitive Types](Chapter-07-Primitive-Types)
- [8. Strings](Chapter-08-Strings)
- [9. Nullable Types](Chapter-09-Nullable-Types)
- [10. Operators](Chapter-10-Operators)
- [11. Type Checking and Conversions](Chapter-11-Type-Checking-and-Conversions)
- [12. Conditional Statements](Chapter-12-Conditional-Statements)
- [13. Loops](Chapter-13-Loops)
- [14. Functions](Chapter-14-Functions)
- [15. Scope and Lifetime](Chapter-15-Scope-and-Lifetime)

## Part III · Data Structures

- **16. Arrays (planned)**. Fixed-size arrays in ordinary VO4 source are planned. Use [Lists](Chapter-17-Lists) for indexed sequences today.
- [17. Lists](Chapter-17-Lists)
- [18. Sets](Chapter-18-Sets)
- [19. Maps and Dictionaries](Chapter-19-Maps-and-Dictionaries)
- [20. Enumerations and Flags](Chapter-20-Enumerations-and-Flags)
- [21. Structs](Chapter-21-Structs)

## Part IV · Object-Oriented Programming

- [22. Classes and Objects](Chapter-22-Classes-and-Objects)
- [23. Fields and Properties](Chapter-23-Fields-and-Properties)
- [24. Methods](Chapter-24-Methods)
- [25. Constructors](Chapter-25-Constructors)
- [26. Encapsulation](Chapter-26-Encapsulation)
- [27. Composition](Chapter-27-Composition)
- [28. Inheritance, Abstraction, and Polymorphism](Chapter-28-Inheritance-Abstraction-and-Polymorphism)

## Part V · Memory Management

- [29. Memory Model](Chapter-29-Memory-Model)
- [30. Strong References](Chapter-30-Strong-References)
- [31. Weak References](Chapter-31-Weak-References)
- [32. Embedded Objects](Chapter-32-Embedded-Objects)
- [33. Ownership in Collections](Chapter-33-Ownership-in-Collections)
- [34. Passing Objects to Functions](Chapter-34-Passing-Objects-to-Functions)
- [35. Object Destruction](Chapter-35-Object-Destruction)
- [36. Memory Safety](Chapter-36-Memory-Safety)

## Part VI · Advanced Language Features

- [37. Closures and Callbacks](Chapter-37-Closures-and-Callbacks)
- [38. Generics](Chapter-38-Generics)
- [39. Exceptions and Error Handling](Chapter-39-Error-Handling)
- [40. Imports and Modules](Chapter-40-Imports-and-Modules)
- [40a. Packages](Chapter-40a-Packages)
- [File I/O: ASCII, UTF-8, and binary files](File-IO)

## Part VII · Concurrency and Asynchronous Programming

- **41. Asynchronous Programming (planned)**. Tasks, explicit async blocks, and await are planned.
- **42. Atomic Blocks (planned)**. Non-suspending atomic blocks are planned.
- **43. Isolates (planned)**. Independent heaps and isolate execution are planned.
- **44. Channels (planned)**. Bounded FIFO channels and snapshot transfer are planned.
- **45. Concurrency Safety (planned)**. Isolate termination, snapshot semantics, and restrictions on shared state remain design topics.

See the [concurrency design](https://github.com/ngotrungdao/vo4/blob/main/docs/design/concurrency.md) and [implementation roadmap](https://github.com/ngotrungdao/vo4/blob/main/docs/roadmap.md).

## Part VIII · Native Interoperability

- [46. C Interoperability](Chapter-46-C-Interoperability)
- [47. Native Compilation](Chapter-47-Native-Compilation)

## Part IX · Software Development

- [48. Testing and Debugging](Chapter-48-Testing-and-Debugging)
- [49. Performance](Chapter-49-Performance)

## Part X · Practical Projects

- [50. Practical Applications](Chapter-50-Practical-Applications)

## Reference documentation

| Resource | Use it to find |
| --- | --- |
| [Language Reference](Language-Reference) | Language rules and method tables for strings and collections |
| [Syntax and built-in APIs](https://github.com/ngotrungdao/vo4/blob/main/docs/design/syntax.md) | Detailed syntax decisions, conversions, built-in APIs, and platform-specific contracts |
| [Master design specification](https://github.com/ngotrungdao/vo4/blob/main/docs/design/master-specification.md) | Broader language design and rationale |
| [Ownership design](https://github.com/ngotrungdao/vo4/blob/main/docs/design/ownership.md) | Memory model, ownership, and cleanup rules |
| [Compiler architecture](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/compiler.md) | Compiler phases and code generation |
| [Runtime architecture](https://github.com/ngotrungdao/vo4/blob/main/docs/implementation/runtime.md) | Runtime memory design and verification |
