# Module 1 Python Programs

This README contains five Python programming exercises, including their aims, procedures, program code, and sample outputs.

---

## 1. Conditional Statements: Even or Odd Checker

### Aim

To write a Python program that checks whether a given number is even or odd using `if...else` statements.

### Procedure

1. Read an integer from the user.
2. Store the input in a variable named `a`.
3. Use the modulo operator to check the remainder when `a` is divided by `2`.
4. If `a % 2 == 0`, print `EVEN`; otherwise, print `ODD`.
5. Run the program for both even and odd inputs.

### Program Code

```python
a = int(input())

if a % 2 == 0:
    print("EVEN")
else:
    print("ODD")
```

### Output

```text
Input: 10
EVEN
```

```text
Input: 7
ODD
```

---

## 2. Boolean Expression Evaluation

### Aim

To write a Python program that evaluates and prints the results of boolean and arithmetic expressions involving `True` and `False`.

### Procedure

1. Assign the result of `0 == True` to `a`.
2. Assign the result of `False == False` to `b`.
3. Assign the result of `True + True` to `c`.
4. Assign the result of `False + 9` to `d`.
5. Print each variable with a descriptive label.

### Program Code

```python
a = 0 == True
b = False == False
c = True + True
d = False + 9

print("a is", a)
print("b is", b)
print("c:", c)
print("d:", d)
```

### Output

```text
a is False
b is True
c: 2
d: 9
```

---

## 3. Character Literals

### Aim

To write a Python program that prints the character literals `'T'` and `'a'`.

### Procedure

1. Use `print()` to display the character literal `'T'`.
2. Use `print()` to display the character literal `'a'`.
3. Execute the program and observe that each character is printed on a separate line.

### Program Code

```python
print('T')
print('a')
```

### Output

```text
T
a
```

---

## 4. Complex Number Creation

### Aim

To write a Python program that reads two integers, creates a complex number using them, and prints the complex number with its real and imaginary parts.

### Procedure

1. Read the real part as an integer and store it in `a`.
2. Read the imaginary part as an integer and store it in `b`.
3. Create a complex number using `complex(a, b)` and store it in `x`.
4. Print the complex number `x`.
5. Print `x.real` to display the real part.
6. Print `x.imag` to display the imaginary part.

### Program Code

```python
a = int(input())
b = int(input())

x = complex(a, b)

print(x)
print(x.real)
print(x.imag)
```

### Output

```text
Input: 3
Input: 4
(3+4j)
3.0
4.0
```

---

## 5. Read and Print a String

### Aim

To write a Python program that reads a string from the user and prints it.

### Procedure

1. Create a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read the user's string and store it in the variable.
3. Use `print()` to display the stored string.

### Program Code

```python
men_stepped_on_the_moon = input()
print(men_stepped_on_the_moon)
```

### Output

```text
Input: Neil Armstrong
Neil Armstrong
```
