# Chapter 5 · Basic Syntax

[Previous chapter](Chapter-04-Program-Structure) · [Course contents](Tutorial) · [Next chapter](Chapter-06-Variables-and-Mutability)

## Introduction

Names, whitespace, and punctuation make up the lexical structure of a program.

## Syntax

```vo4
// comment
/* comment */
int64 v_個数 = 3;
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

The sample uses Vietnamese function and variable names. Names remain case-sensitive regardless of script.

## Rules and restrictions

Identifiers are case-sensitive and accept UTF-8 letters. Lowercase x alone is reserved. Use value prefixes with Japanese, English, or Vietnamese names.

## Advanced example

Continue with [the extended examples and rules](Variables-and-Types). Give quantities the names `v_個数`, `v_quantity`, and `v_số_lượng` in the same block. Print the three values to confirm each declaration is distinct. The course's basic program uses the [repository example](https://github.com/ngotrungdao/vo4/tree/main/examples/02_functions).

## Common mistakes

Writing v_a x2 creates a name token x2. Put whitespace around the multiplication operator.

## Recommended usage

Choose one naming convention for each module and use the ownership prefix consistently.

## Exercises

1. Write equivalent quantity declarations with v_個数, v_quantity, and v_số_lượng.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

UTF-8 source and explicit prefixes make multilingual identifiers usable in the same program.
