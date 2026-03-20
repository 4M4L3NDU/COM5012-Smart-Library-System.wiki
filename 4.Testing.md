# Testing

## Overview
The Smart Library System was tested to ensure that all major features work correctly. Testing focused on book management, borrowing and returning behaviour, loan tracking, input validation, and object-oriented functionality.

---

## Test Cases

| Test ID | Feature | Test Description | Input | Expected Result | Actual Result | Status |
|--------|---------|------------------|-------|-----------------|--------------|--------|
| T1 | View Books | Display all books currently stored in the library | Menu option 1 | All books are listed with title, author, ISBN, and status | Books displayed correctly | Pass |
| T2 | Borrow Book | Borrow a book using a valid ISBN | ISBN: 101 | Book status changes to Borrowed, member borrow count increases, loan added | Worked as expected | Pass |
| T3 | Borrow Book | Attempt to borrow a book with an invalid ISBN | ISBN: 999 | System displays "Book not found" | Worked as expected | Pass |
| T4 | Borrow Limit | Attempt to borrow more than 5 books | Borrow 6 books | 6th borrow is rejected with limit message | Worked as expected | Pass |
| T5 | Return Book | Return a borrowed book using valid ISBN | ISBN: 101 | Book status changes to Available, member borrow count decreases, loan marked returned | Worked as expected | Pass |
| T6 | Return Validation | Attempt to return a book not borrowed by the member | ISBN of unborrowed book | System displays "You did not borrow this book" | Worked as expected | Pass |
| T7 | Add Book | Add a new book with valid details | Title, Author, ISBN | New book is added successfully | Worked as expected | Pass |
| T8 | Duplicate ISBN | Attempt to add a book with an existing ISBN | Existing ISBN | System rejects duplicate ISBN | Worked as expected | Pass |
| T9 | Search Book | Search for an existing book by title | Title: Spider-Man | Matching book is displayed | Worked as expected | Pass |
| T10 | Search Book | Search for a non-existing title | Title: Batman | System displays "Book not found" | Worked as expected | Pass |
| T11 | Input Validation | Enter invalid menu input | Input: abc | System displays invalid input message without crashing | Worked as expected | Pass |
| T12 | Input Validation | Enter out-of-range menu choice | Input: 99 | System displays invalid choice message | Worked as expected | Pass |
| T13 | Display Member Info | Show member details | Menu option 6 | Member information and borrowed book count displayed | Worked as expected | Pass |
| T14 | Display Librarian Info | Show librarian details | Menu option 7 | Librarian information displayed | Worked as expected | Pass |
| T15 | View Loans | Display all loan records | Menu option 8 | Loan list displays ISBN, member ID, and returned status | Worked as expected | Pass |

---

## OOP Testing
- Inheritance was tested by confirming that both Member and Librarian inherit from User.
- Polymorphism was tested by overriding `displayUser()` in derived classes.
- Encapsulation was tested by interacting with class data only through methods.

---

## Summary of Testing
The system passed all core functional tests. Book borrowing and returning worked correctly, including ISBN-based operations and loan tracking. Validation also ensured that invalid inputs and incorrect return attempts were handled safely.

---

## Reflection
Testing showed that the final system is more reliable and better structured than the initial version. The addition of the Librarian and Loan classes improved both the object-oriented design and the ability to test real-world library behaviour.
