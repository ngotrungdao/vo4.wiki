# Chapter 5 · Basic Syntax

[Previous chapter](Chapter-04-Program-Structure) · [Course contents](Tutorial) · [Next chapter](Chapter-06-Variables-and-Mutability)

## Introduction

Names, whitespace, and punctuation make up the lexical structure of a program.

## Syntax

```meo
// comment
/* comment */
int64 v_個数 = 3;
```

## Basic example

Save this complete program as `lesson.meo` in your working directory.

```meo
import std.console { print };
float64 tính_diện_tích(float64 v_dài, float64 v_rộng) {
    return v_dài * v_rộng;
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
& .\dist\meo.exe .\lesson.meo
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

Identifiers are case-sensitive and accept UTF-8 letters. Use value prefixes with Japanese, English, or Vietnamese names. Multiplication uses `*` and division uses `/`.

## Advanced example

Continue with [the extended examples and rules](Variables-and-Types). Give quantities the names `v_個数`, `v_quantity`, and `v_số_lượng` in the same block. Print the three values to confirm each declaration is distinct. The course's basic program uses the [repository example](https://github.com/ngotrungdao/meo/tree/deepseek_work/examples/02_functions).

## Common mistakes

Writing `v_a*2` is valid. Keep the ownership prefix on every value name.

## Recommended usage

Choose one naming convention for each module and use the ownership prefix consistently.

## Exercises

1. Write equivalent quantity declarations with v_個数, v_quantity, and v_số_lượng.
2. State the expected result before running your change. Record the actual output or compiler diagnostic.

## Summary

UTF-8 source and explicit prefixes make multilingual identifiers usable in the same program.
