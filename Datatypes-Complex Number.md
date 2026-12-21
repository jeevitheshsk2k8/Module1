# Datatypes-Complex Number Creation in Python

## Aim

To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## Procedure

1. Read the real part as an integer and store it in `a`.
2. Read the imaginary part as an integer and store it in `b`.
3. Create a complex number using `complex(a, b)` and store it in `x`.
4. Print the complex number `x`.
5. Print `x.real` to display the real part.
6. Print `x.imag` to display the imaginary part.

## Program Code

```python
a = int(input())
b = int(input())

x = complex(a, b)

print(x)
print(x.real)
print(x.imag)
```

## Output

```text
Input: 3
Input: 4
(3+4j)
3.0
4.0
```

## Result

The program successfully creates a complex number and displays its real and imaginary parts.
