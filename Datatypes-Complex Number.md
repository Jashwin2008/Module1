# 🧮 Datatypes-Complex Number Creation in Python

## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the real part of `x` using `x.real`.
6. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
```
# Read the real and imaginary parts
a = int(input())
b = int(input())

# Create the complex number
x = complex(a, b)

# Print the complex number and its parts
print(x)
print(x.real)
print(x.imag)
```

## Output
```
(3+4j)
3.0
4.0
```
## Result
Thus, the Python program to create a complex number from two integers and print it along with its real and imaginary parts was written and executed successfully, and the output was verified.
