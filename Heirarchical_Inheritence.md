# Hierarchical Inheritance in Python

This Python project demonstrates **Hierarchical Inheritance** using a base class `Details` and two derived classes `Employee` and `Patient`. The program collects and displays details for both employees and patients.

## 🎯 Aim

To write a Python program that uses **Hierarchical Inheritance** to input and display **Employee** and **Patient** details.

## 📘 Description

- **Base Class:** `Details`
  - Stores common attributes: `name`, `age`
  - Provides methods: `getName()`, `getAge()`

- **Derived Class 1:** `Employee`
  - Inherits from `Details`
  - Adds: `employee_id`, `department`
  - Method: `getEmployeeDetails()`

- **Derived Class 2:** `Patient`
  - Inherits from `Details`
  - Adds: `patient_id`, `disease`
  - Method: `getPatientDetails()`

## 🧠 Algorithm

1. Create base class `Details` with common attributes.
2. Create `Employee` class extending `Details`, adding employee-specific data.
3. Create `Patient` class extending `Details`, adding patient-specific data.
4. Get user input for employee and patient data.
5. Display collected information using class methods.

## Program
class Person:
    def get_person_details(self):
        self.name = input("Enter name: ")
        self.age = int(input("Enter age: "))

    def display_person_details(self):
        print(f"Name: {self.name}")
        print(f"Age: {self.age}")


class Employee(Person):
    def get_employee_details(self):
        self.get_person_details()
        self.emp_id = input("Enter employee ID: ")
        self.department = input("Enter department: ")
        
   def display_employee_details(self):
        print("\n--- Employee Details ---")
        self.display_person_details()
        print(f"Employee ID: {self.emp_id}")
        print(f"Department: {self.department}")


class Patient(Person):
    def get_patient_details(self):
        self.get_person_details()
        self.patient_id = input("Enter patient ID: ")
        self.ailment = input("Enter ailment: ")

   def display_patient_details(self):
        print("\n--- Patient Details ---")
        self.display_person_details()
        print(f"Patient ID: {self.patient_id}")
        print(f"Ailment: {self.ailment}")


emp = Employee()
emp.get_employee_details()
emp.display_employee_details()

patient = Patient()
patient.get_patient_details()
patient.display_patient_details()

## Sample Output

Enter name: Karthik
Enter age: 29
Enter employee ID: E104
Enter department: Engineering

--- Employee Details ---
Name: Karthik
Age: 29
Employee ID: E104
Department: Engineering
Enter name: Meera
Enter age: 34
Enter patient ID: P208
Enter ailment: Seasonal Fever

--- Patient Details ---
Name: Meera
Age: 34
Patient ID: P208
Ailment: Seasonal Fever

## Result

The program demonstrates hierarchical inheritance where both Employee and Patient inherit common attributes and methods from Person while defining their own specific fields, successfully accepting user input and displaying both sets of details.
