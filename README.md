Student Data Organizer

This project is a simple Python-based console application that allows users to manage student information without using functions.
The system supports adding, displaying, updating, and deleting student records, as well as listing all unique subjects offered.
📌 Features
1. Add Student

Allows entering: - Student ID\

    Name\
    Age\
    Date of Birth\
    Grade\
    Subjects (comma-separated)

2. Display All Students

Shows all stored student records in a structured format.
3. Update Student Information

Modify existing student details using their Student ID.
4. Delete Student

Removes a student from the list by Student ID.
5. Display Subjects Offered

Lists all unique subjects added across all students.
6. Exit

Terminates the program.
🧾 Source Code
print("Welcome to the Student Data Organizer!")

student = []

while True:
    print("\nSelect an option")
    print("1. Add student")
    print("2. Display all students")
    print("3. Update student information")
    print("4. Delete student")
    print("5. Display subjects offered")
    print("6. Exit")

    choice = input("Enter your choice (1-6): ")

    # ------------------- Add Student -------------------
    if choice == "1":
        print("Enter student details:")
        
        s = {
            "student id": input("Student ID: "),
            "Name": input("Name: "),
            "Age": input("Age: "),
            "Grade": input("Grade: "),
            "dob": input("DOB: "),
            "subject": [sub.strip() for sub in input("Subject (comma-separated): ").split(",")]
        }

        student.append(s)
        print("Student added successfully.")

    # ------------------- Display Students -------------------
    elif choice == "2":
        if not student:
            print("No student data found.")
        else:
            for s in student:
                print(f"\nStudent ID: {s['student id']} | Name: {s['Name']} | Age: {s['Age']} | "
                      f"Grade: {s['Grade']} | DOB: {s['dob']} | "
                      f"Subjects: {', '.join(s['subject'])}")

    # ------------------- Update Student -------------------
    elif choice == "3":
        student_id = input("Enter student ID to update: ")

        for s in student:
            if s["student id"] == student_id:
                s["Name"] = input("Enter new Name: ")
                s["Age"] = input("Enter new Age: ")
                s["Grade"] = input("Enter new Grade: ")
                s["dob"] = input("Enter new DOB: ")
                s["subject"] = [sub.strip() for sub in input("Enter new subjects (comma-separated): ").split(",")]
                print("Student details updated successfully.")
                break
        else:
            print("Student not found.")

    # ------------------- Delete Student -------------------
    elif choice == "4":
        student_id = input("Enter student ID to delete: ")

        for s in student:
            if s["student id"] == student_id:
                student.remove(s)
                print("Student deleted successfully.")
                break
        else:
            print("Student not found.")

    # ------------------- Display Subjects Offered -------------------
    elif choice == "5":
        subject = set()

        for s in student:
            for sub in s["subject"]:     
                subject.add(sub.strip())

        if subject:
            print("\nSubjects Offered:")
            for sub in sorted(subject):
                print("-", sub)
        else:
            print("No subjects available.")

    # ------------------- Exit -------------------
    elif choice == "6":
        print("Exiting the program... Goodbye!")
        break

    else:
        print("Invalid choice. Please try again.")
