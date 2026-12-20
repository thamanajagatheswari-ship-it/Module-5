# Arithmetic Operations Using Multiple Inheritance in Python

This Python program demonstrates **multiple inheritance** by performing basic arithmetic operations — Addition, Subtraction, and Division — using three classes.

## 🎯 Aim

To write a Python program to calculate **Add, Sub & Division** using **Multiple Inheritance**.

## 🧠 Algorithm

1. **Define `Calculation1` class**
   - Contains `Summation(a, b)` method to return the sum of two numbers.
2. **Define `Calculation2` class**
   - Contains `Subtraction(a, b)` method to return the difference of two numbers.
3. **Define `Derived` class**
   - Inherits from both `Calculation1` and `Calculation2`.
   - Contains `Division(a, b)` method to return the division result.
4. **Input**
   - Prompt the user to enter two numbers.
5. **Process**
   - Create an object of the `Derived` class.
   - Call `Summation`, `Subtraction`, and `Division` methods.
6. **Output**
   - Display the results of the three operations.

## 💻 Program 
class Addition:
    def add(self, a, b):
        return a + b


class Subtraction:
    def subtract(self, a, b):
        return a - b


class Division:
    def divide(self, a, b):
        if b == 0:
            return "Error: Division by zero is not allowed."
        return a / b


class Calculator(Addition, Subtraction, Division):
    pass


calc = Calculator()
x = float(input("Enter first number: "))
y = float(input("Enter second number: "))

print("Addition:", calc.add(x, y))
print("Subtraction:", calc.subtract(x, y))
print("Division:", calc.divide(x, y))

## Output Example
Enter first number: 20
Enter second number: 4
Addition: 24.0
Subtraction: 16.0
Division: 5.0

## Result
The Calculator class inherits from Addition, Subtraction, and Division using multiple inheritance, allowing a single Calculator object to compute addition (24.0), subtraction (16.0), and division (5.0) for 20 and 4.
