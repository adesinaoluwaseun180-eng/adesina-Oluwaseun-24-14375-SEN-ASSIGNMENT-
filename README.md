# adesina-Oluwaseun-24-14375-SEN-ASSIGNMENT-
24/14375 COMPUTER SCIENCE

---

## 🐍 Upgraded Python Code  
Save this as **student_management.py**

```python
import csv
import os

FILE_NAME = "students.csv"

def load_students():
    students = []
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, mode="r", newline="") as file:
            reader = csv.DictReader(file)
            students = list(reader)
    return students

def save_students(students):
    with open(FILE_NAME, mode="w", newline="") as file:
        fieldnames = ["ID", "Name", "Age", "Course"]
        writer = csv.DictWriter(file, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(students)

def add_student(students):
    student_id = input("Enter student ID: ")

    for s in students:
        if s["ID"] == student_id:
            print("Student ID already exists!\n")
            return

    name = input("Enter name: ")
    age = input("Enter age: ")
    course = input("Enter course: ")

    students.append({
        "ID": student_id,
        "Name": name,
        "Age": age,
        "Course": course
    })

    save_students(students)
    print("Student added successfully!\n")

def view_students(students):
    if not students:
        print("No students found.\n")
        return

    print("\nID\tName\tAge\tCourse")
    print("-" * 30)
    for s in students:
        print(f"{s['ID']}\t{s['Name']}\t{s['Age']}\t{s['Course']}")
    print()

def search_student(students):
    student_id = input("Enter student ID: ")
    for s in students:
        if s["ID"] == student_id:
            print(s, "\n")
            return
    print("Student not found.\n")

def update_student(students):
    student_id = input("Enter student ID to update: ")
    for s in students:
        if s["ID"] == student_id:
            s["Name"] = input("Enter new name: ")
            s["Age"] = input("Enter new age: ")
            s["Course"] = input("Enter new course: ")
            save_students(students)
            print("Student updated successfully!\n")
            return
    print("Student not found.\n")

def delete_student(students):
    student_id = input("Enter student ID to delete: ")
    for s in students:
        if s["ID"] == student_id:
            students.remove(s)
            save_students(students)
            print("Student deleted successfully!\n")
            return
    print("Student not found.\n")

def menu():
    students = load_students()

    while True:
        print("=== Student Management System ===")
        print("1. Add Student")
        print("2. View Students")
        print("3. Search Student")
        print("4. Update Student")
        print("5. Delete Student")
        print("6. Exit")

        choice = input("Choose an option: ")

        if choice == "1":
            add_student(students)
        elif choice == "2":
            view_students(students)
        elif choice == "3":
            search_student(students)
        elif choice == "4":
            update_student(students)
        elif choice == "5":
            delete_student(students)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.\n")

menu()
