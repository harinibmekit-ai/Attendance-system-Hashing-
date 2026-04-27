Description:

This project is a simple Attendance Management System implemented using Hashing (Hash Map / Dictionary) in Python.
It allows users to efficiently store, update, search, and delete student attendance records.
The system uses student roll numbers as keys and attendance status (Present/Absent) as values, ensuring fast access and retrieval.

Features:
  1. Mark attendance (Add/Update)
  2. Display all attendance records
  3. Search attendance by roll number
  4. Delete attendance record
  5. Fast operations using hashing (O(1) time complexity)

Concept Used :

Data Structure: Hash Map (Dictionary in Python)

Key: Student Roll Number

Value: Attendance Status

Technologies Used :
Python 3
Basic Data Structures (Hashing)

Project Structure: 

attendance-system/
│── attendance.py
│── README.md
How to Run:
Install Python (if not already installed)
Clone this repository:

git clone https://github.com/your-username/attendance-system.git
Navigate to the project folder:

cd attendance-system
Run the program:

python attendance.py 

Sample Output:

===== Attendance System =====
1. Mark Attendance
2. Display Attendance
3. Search Attendance
4. Delete Record
5. Exit
 Example:

Input:
Roll No: 101 → Present

Stored as:
{101: "Present"}
 
Advantages:
Fast data access using hashing
Simple and easy to use
Scalable for large number of students

Future Enhancements:
Save data to file/database
Add GUI interface
Generate attendance reports
Login system for teachers

