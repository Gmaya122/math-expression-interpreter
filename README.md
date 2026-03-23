# Math Expression Interpreter

A Python program that evaluates basic arithmetic expressions entered as plain text.

## What it does

Takes a math expression in the format `x operator y` (e.g. `3 + 5`) and calculates the result, supporting addition, subtraction, multiplication, and division.

## How to run

```bash
python interpretor.py
```

**Example:**
```
Expression?: 10 / 4
2.5
```

## Supported operators

| Operator | Function |
|----------|----------|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |

## Concepts used

- String `.split()` to parse input into parts
- Multiple variable assignment in one line (`x, y, z = ...`)
- Type conversion with `float()`
- Conditional logic with `if / elif`
- f-string formatting with `:.1f` for one decimal place

## Built with

- Python 3
- CS50x — Introduction to Programming with Python
