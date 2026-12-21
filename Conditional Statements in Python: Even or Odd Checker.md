# Conditional Statements in Python: Even or Odd Checker

## Aim

To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## Procedure

1. Read an integer from the user.
2. Store the input in a variable named `a`.
3. Use the modulo operator to check the remainder when `a` is divided by `2`.
4. If `a % 2 == 0`, print `EVEN`; otherwise, print `ODD`.

## Program Code

```python
a = int(input())

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

## Output

```text
Input: 10
EVEN
```

```text
Input: 7
ODD
```

## Result

The program successfully identifies even and odd integers using a conditional statement.
