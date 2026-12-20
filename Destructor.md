# Destructor in Python

This project demonstrates how to implement a **destructor** in Python using a simple class.

## 🚀 Overview

The program defines a class `Demo` with:

- A **constructor** `__init__` that initializes an instance variable and prints a message.
- A **destructor** `__del__` that prints a message when the object is destroyed.

## 🧠 Algorithm

1. Define a class named `Demo`.
2. Inside the class, define the `__init__` method:
   - Initialize an instance variable `status` with the value `"Alive"`.
   - Print the value of `status`.
3. Define the `__del__` method:
   - Print a message indicating the object is being destroyed.
4. Outside the class:
   - Create an instance of the `Demo` class.
   - Delete the object using the `del` keyword.
## Program
class Demo:
    def __init__(self, name):
        self.name = name
        print(f"Object '{self.name}' created.")

  def __del__(self):
        print(f"Destructor called: Object '{self.name}' destroyed.")


obj = Demo("Sample")
print("Doing some work...")
del obj
print("End of program.")

## 🧪 Output

Object 'Sample' created.

Doing some work...

Destructor called: Object 'Sample' destroyed.

End of program.

## Result
The program defines the Demo class with __init__ and __del__, executes the destructor when del obj deletes the object reference, and prints the cleanup message before the program ends.
