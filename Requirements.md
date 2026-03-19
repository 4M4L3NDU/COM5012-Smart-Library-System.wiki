## . Requirements version 1 

### Functional requirements

The system shall allow a member to view book details.

The system shall allow a member to borrow a book.

The system shall allow a member to return a book.

The system shall update a book’s status when it is borrowed.

The system shall update a book’s status when it is returned.

The system shall prevent a member from borrowing a book that is already borrowed.

The system shall keep track of how many books a member has borrowed.

The system shall display whether a book is available or borrowed.

### Non-functional requirements

The system shall be implemented in C++ using object-oriented principles.

The system shall demonstrate encapsulation, inheritance, and polymorphism.

The system shall be simple to use through a console interface.

The system shall enforce the rule that a member can borrow a maximum of 5 books.


# Requirements – Version 2 (Enhanced System)

## Overview
The Smart Library System was extended from the initial design to include additional functionality and improved usability. This version introduces ISBN-based operations, input validation, and additional classes to enhance the system design.

---

## Functional Requirements

### R1: View Books
The system shall allow the user to view all books in the library.

### R2: Borrow Book (ISBN)
The system shall allow a member to borrow a book using its ISBN.

### R3: Return Book (ISBN)
The system shall allow a member to return a book using its ISBN.

### R4: Add Book
The system shall allow a librarian to add new books to the library.

### R5: Search Book
The system shall allow users to search for a book by title.

### R6: Loan Tracking
The system shall track all borrowing activity using loan records.

### R7: Return Validation
The system shall ensure that a member can only return books they have borrowed.

### R8: Borrow Limit
The system shall restrict members to borrowing a maximum of 5 books.

### R9: Display User Information
The system shall display member and librarian details.

### R10: Input Validation
The system shall validate user input to prevent invalid entries.

---

## Non-Functional Requirements

### N1: Usability
The system shall provide a clear and simple menu interface.

### N2: Maintainability
The system shall be modular and use separate classes for different responsibilities.

### N3: Reliability
The system shall handle invalid input without crashing.

---

## Improvements from Version 1

- Borrowing and returning now use ISBN instead of list index
- Input validation added to improve user experience
- Loan records introduced to track borrowing activity
- Librarian class added for better system structure
- Return validation implemented to ensure correct behaviour
- System design improved with additional classes and relationships

---

## Summary
Version 2 significantly improves the system by enhancing functionality, usability, and object-oriented design.