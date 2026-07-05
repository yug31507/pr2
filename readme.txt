        STUDENT DATA ORGANIZER
=========================================

An intermediate-level console application written in Python to manage and organize student records efficiently. This project demonstrates core programming principles and Python's collection types.

🚀 KEY FEATURES
-----------------------------------------
1. Add Student: Capture Student ID, Name, Age, DOB, and Subjects.
2. Display All Students: Format and output detailed student profile reports.
3. Delete Student: Remove student records permanently by ID.
4. Update Student: Modify existing student data (Age or Subjects).
5. Display Unique Subjects: Track global subject offerings without duplicates.
6. Exit: Cleanly terminate the application loop.

🛠️ CONCEPTS APPLIED
-----------------------------------------
- Collection Data Types: 
  * List: Main student record catalog (`student = []`).
  * Dictionary: Structural format for profiles (`st_record = {}`).
  * Tuple: Immutable pairing for identifying data (`(sid, dob)`).
  * Set: Unique global subjects tracking (`subject = set()`).
- Mutability & Immutability: Safely managing modifications vs protected fields.
- String Manipulation & Formatting: Dynamic multiline f-strings and input processing (`.split()`, `.strip()`, `.join()`).
- Type Casting: Robust data sanitization (`int()`, `float()`).
- The 'del' Keyword: Secure item deletion from in-memory lists during removal actions.

📦 GETTING STARTED
-----------------------------------------
1. Ensure Python 3.x is installed on your machine.
2. Download or clone `project.py`.
3. Run the script using your terminal:
   python project.py

```