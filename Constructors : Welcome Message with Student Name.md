# # Constructors in Python: Welcome Message with Student Name

## 🎯 Aim
To write a Python program that creates a **Student** class with a **default constructor** and a method to display a welcome message along with the student’s name provided by the user.

## 🧠 Algorithm
1. **Get user input**: Accept the student's name from the user.
2. **Define the class**: Create a class `Student` with a default constructor (`__init__`).
3. **Default Constructor**: In the constructor, assign the user input (student name) to an instance variable `self.a`.
4. **Display Message**: Define a method `show` that prints "This is non-parameterized constructor" and a welcome message with the student’s name.
5. **Execute the Program**: Instantiate the `Student` class and call the `show` method.

## 🧾 Program
class Student:
    def __init__(self):
        self.name = input("Enter student name: ")

   def display_welcome(self):
        print(f"Welcome, {self.name}!")


student = Student()
student.display_welcome()

## Output

Enter student name: Aarav
Welcome, Aarav!


## Result
The program creates a Student object using its default constructor (__init__), reads the student's name from user input (Aarav), and displays the welcome message (Welcome, Aarav!) via display_welcome().
