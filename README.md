PR 6 - File Operator

Personal Journal Manager

Objective

The objective of this project is to develop a Personal Journal Manager using Python File Handling and Object-Oriented Programming (OOP). The system allows users to store, view, search, and delete journal entries while demonstrating different file handling modes and exception handling techniques.

Features

- Create Journal File
- Add New Journal Entries
- View All Journal Entries
- Search Journal Entries
- Delete All Journal Entries
- Timestamp for Every Entry
- Exception Handling
- Menu-Driven Interface


Concepts Implemented

1. Object-Oriented Programming (OOP)

The project uses a class called:

class JournalManager:

All journal operations are encapsulated within this class.


2. Constructor

The constructor initializes the journal file name.

def __init__(self):
    self.filename = "journal.txt"



3. File Handling Modes

x Mode (Create)

Creates a new file.

open("journal.txt", "x")

Raises an error if the file already exists.



a Mode (Append)

Adds new journal entries without deleting previous entries.

open("journal.txt", "a")



r Mode (Read)

Reads and displays journal entries.

open("journal.txt", "r")



w Mode (Write)

Used to clear all journal entries.

open("journal.txt", "w")

This overwrites the file contents.


4. Exception Handling

The following exceptions are handled:

FileNotFoundError

except FileNotFoundError:

Occurs when the file does not exist.


PermissionError

except PermissionError:

Occurs when the program does not have permission to access the file.


Generic Exception

except Exception as e:

Handles unexpected errors.


5. Timestamp

Each journal entry is stored with the current date and time.

Example:

[2026-06-24 15:30:45]
Today I learned Python File Handling.


Menu Options

1. Add New Entry
2. View All Entries
3. Search for an Entry
4. Delete All Entries
5. Exit


Project Workflow

Start Program
      |
      v
Create Journal File
      |
      v
Display Menu
      |
      +----> Add Entry
      |
      +----> View Entries
      |
      +----> Search Entries
      |
      +----> Delete Entries
      |
      +----> Exit


Files Used

journal.txt

All journal entries are stored in this text file.

---

Sample Journal Entry

[2026-06-24 18:45:00]
Today was a productive day. I learned about Python file handling.


Requirements

- Python 3.x
- No external libraries required


How to Run

Step 1

Open terminal or command prompt.

Step 2

Navigate to the project folder.

Step 3

Run:

python file_operator.py


Assumptions

- Journal entries are stored in a text file named "journal.txt".
- Users enter valid text data.
- Search is case-insensitive.
- Multiple journal entries can be stored in the same file.



Output Screenshots

Include screenshots of:

1. Main Menu
2. Add Entry
3. View Entries
4. Search Entry
5. Delete Entries
6. File Not Found Error
7. Invalid Menu Option


Learning Outcomes

After completing this project, the following concepts were understood:

- File Handling
- Reading and Writing Files
- Append Operations
- File Creation
- Exception Handling
- Object-Oriented Programming
- Menu-Driven Programming
- Date and Time Handling



Author

Name: Premsagar Meena 

Project: PR 6 - File Operator
