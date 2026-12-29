Student Expense Manager

Project Description

Student Expense Manager is a Java-based application developed to help students manage and track their daily expenses. It allows students to record expenses, organize them into different categories, set a monthly budget, and generate expense reports.

Objectives

- To record and manage student expenses.
- To categorize expenses.
- To set and manage a monthly budget.
- To calculate total and monthly expenses.
- To generate expense reports.
- To save expense records in a text file.

Technologies Used

- Java Programming Language
- Object-Oriented Programming (OOP)
- File Handling
- Exception Handling
- Scanner Class

Expense Categories

1. Food
2. Travel
3. Education
4. Entertainment

Main Features

1. Add Expense – Records expense details such as category, amount, description, and date.
2. View Expenses – Displays all recorded expenses.
3. Generate Report – Shows total expenses, category-wise expenses, and monthly expenses.
4. Change Monthly Budget – Allows the user to update the monthly budget.
5. Budget Validation – Prevents expenses from exceeding the monthly budget.
6. File Handling – Saves expense records in "expenses.txt".

OOP Concepts Used

- Encapsulation: Private data members in Student and Budget classes.
- Inheritance: Expense is the parent class of different expense categories.
- Abstraction: Expense is an abstract class.
- Polymorphism: Method overloading and method overriding.
- Interface: Reportable interface is used to generate reports.
- Exception Handling: Custom exceptions handle invalid amounts and exceeded budgets.

How to Run

1. Install Java JDK.
2. Save the source code as "StudentExpenseManager.java" inside the "studentexpenses" package folder.
3. Open a terminal in the parent folder.
4. Compile using:
   "javac studentexpenses/StudentExpenseManager.java"
5. Run using:
   "java studentexpenses.StudentExpenseManager"

File Storage

Expense records are saved in a text file named "expenses.txt" in the program's working directory.

Conclusion

The Student Expense Manager provides a simple way for students to track their expenses and manage their monthly budget. It demonstrates Java OOP concepts, exception handling, and file handling.
