# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program

*AI-assisted reference solution for learning and practice.*

```python
def result(a, b):
    if b == 0:
        raise ValueError("Divisor must not be zero.")
    return a % b

a = int(input("Dividend: "))
b = int(input("Divisor: "))
try:
    print("Modulo:", result(a, b))
except ValueError as error:
    print(error)
```

## Output

```text
Dividend: 29
Divisor: 6
Modulo: 5
```

Additional test case:

```text
Dividend: 10
Divisor: 0
Divisor must not be zero.
```

## Result

The function returns the remainder and rejects a zero divisor.
