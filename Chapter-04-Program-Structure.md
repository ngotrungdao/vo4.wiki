# Chapter 4 · Program Structure

[Previous chapter](Chapter-03-Hello-World) · [Course contents](Tutorial) · [Next chapter](Chapter-05-Basic-Syntax)

## Introduction

A source file contains declarations. A function body contains statements. Expressions compute values used by those statements.

## Syntax

```text
Result name(Parameters) { statements }
```

## Basic example

Save this complete program as `lesson.vo4` in your working directory.

```vo4
// x means multiply
// : means divide
// x is an operator and cannot be used as a standalone identifier
// function name can be utf8.
// for transpiler: just do something like: var1 --> tính_diện_tích, var2 --> v_dài, var3 --> v_rộng
// that way, it's easier when transpiling to c

float64 tính_diện_tích(float64 v_dài, float64 v_rộng) {
    return v_dài x v_rộng;
}

void in_thông_tin(float64 v_dài, float64 v_rộng) {
    print(`chiều dài: ${v_dài}cm, chiều rộng: ${v_rộng}cm`);
}

void main() {
    float64 v_dài = 12.5;
    float64 v_rộng = 6.0;
    in_thông_tin(v_dài, v_rộng);
    print(`diện tích: ${tính_diện_tích(v_dài, v_rộng)}cm²`);
}
```

From the Windows repository root with the source saved there:

```powershell
& .\dist\vo4c.exe .\lesson.vo4
if ($LASTEXITCODE -eq 0) { & .\lesson.exe }
```

Expected output:

```text
chiều dài: 12.5cm, chiều rộng: 6cm
diện tích: 75cm²
```

## Behavior and semantics

The caller passes dimensions to the helper. Its `return` supplies the computed area to a template expression.

## Rules and restrictions

A call such as area(2, 3) is an expression. A call followed by a semicolon is a statement. Braces delimit a block.

## Advanced example

Continue with [the extended examples and rules](Getting-Started). Move a helper to a second source file in the same compilation unit. Pass both files to `vo4c`, with the intended output basename first. The course's basic program uses the [repository example](https://github.com/ngotrungdao/vo4/tree/main/examples/02_functions).

## Common mistakes

Putting a print statement directly outside any function is rejected.

## Recommended usage

Keep the entry point readable by moving individual computations into named helpers.

## Exercises

1. Extract an expression from main into a helper function and call it twice.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

Declarations define names. Blocks group execution and delimit local lifetimes.
