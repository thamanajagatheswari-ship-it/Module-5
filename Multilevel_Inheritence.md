# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
class Person:
    def get_name(self):
        self.name = input("Enter name: ")

 def display_name(self):
        print(f"Name: {self.name}")


class PersonWithAge(Person):
    def get_age(self):
        self.age = int(input("Enter age: "))

    def display_age(self):
        print(f"Age: {self.age}")


class PersonLocation(PersonWithAge):
    def get_location(self):
        self.location = input("Enter location: ")

 def display_location(self):
        print(f"Location: {self.location}")


p = PersonLocation()
p.get_name()
p.get_age()
p.get_location()

print("\n--- Person Details ---")
p.display_name()
p.display_age()
p.display_location()


## Sample Output

Enter name: Ananya
Enter age: 22
Enter location: Chennai

--- Person Details ---
Name: Ananya
Age: 22
Location: Chennai

## Result
The program demonstrates multilevel inheritance along the chain Person -> PersonWithAge -> PersonLocation, allowing an instance of PersonLocation to access methods from all levels to input and display the name (Ananya), age (22), and location (Chennai).
