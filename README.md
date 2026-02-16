# student_management.py

import json

class Student:
    def __init__(self, name, roll, marks):
        self.name = name
        self.roll = roll
        self.marks = marks

    def to_dict(self):
        return {
            "name": self.name,
            "roll": self.roll,
            "marks": self.marks
        }

def load_students():
    try:
        with open("students.json", "r") as f:
            return json.load(f)
    except:
        return []

def save_students(data):
    with open("students.json", "w") as f:
        json.dump(data, f, indent=4)

def add_student():
    name = input("Enter Name: ")
    roll = input("Enter Roll: ")
    marks = input("Enter Marks: ")

    student = Student(name, roll, marks)
    data = load_students()
    data.append(student.to_dict())
    save_students(data)
    print("Student Added Successfully!")

def view_students():
    data = load_students()
    for s in data:
        print(s)

while True:
    print("\n1. Add Student")
    print("2. View Students")
    print("3. Exit")

    choice = input("Enter choice: ")

    if choice == "1":
        add_student()
    elif choice == "2":
        view_students()
    elif choice == "3":
        break
    else:
        print("Invalid choice")
