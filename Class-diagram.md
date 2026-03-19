# Class Diagram – Version 1

## Classes to include

### User

userId : int

name : string

displayInfo()

### Member : User

borrowedCount : int

borrowBook(Book& book)

returnBook(Book& book)

displayInfo()

### Book

title : string

author : string

available : bool

displayBook()

borrowBook()

returnBook()

<img width="162" height="542" alt="image" src="https://github.com/user-attachments/assets/3c75217d-4c52-4e02-a93a-4b40b782f89e" />

# Class Diagram – Version 2

## Overview
The Version 2 class diagram was updated to reflect the enhanced Smart Library System design. Additional classes were introduced to improve structure, functionality, and object-oriented design.

## Classes Included
- **Book**
- **User**
- **Member**
- **Librarian**
- **Loan**
- **Library**

## Key Design Changes from Version 1
- Added **Librarian** class as a second subclass of `User`
- Added **Loan** class to track borrowing records
- Extended **Library** to manage both books and loans
- Improved interaction between classes for borrowing, returning, and validation

## Inheritance
- `Member` inherits from `User`
- `Librarian` inherits from `User`

This demonstrates inheritance and allows polymorphism through the overridden `displayUser()` method.

## Associations
- `Library` stores a collection of `Book` objects
- `Library` stores a collection of `Loan` objects
- `Librarian` can add books to `Library`
- `Member` can borrow and return `Book` objects
- `Loan` stores the relationship between a borrowed book and the member who borrowed it

## OOP Concepts Demonstrated
- **Encapsulation** through private attributes and public methods
- **Inheritance** through `Member : User` and `Librarian : User`
- **Polymorphism** through overriding `displayUser()`
- **Modularity** through separate classes with specific responsibilities

<img width="702" height="851" alt="Untitled Diagram drawio (1)" src="https://github.com/user-attachments/assets/06ef458a-019e-43e1-9f23-4dcbb320c3be" />

## Summary
Version 2 of the class diagram provides a more complete and realistic Smart Library System design by separating responsibilities across multiple interacting classes.
