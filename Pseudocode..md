### The following pseudocode describes the main program flow and the key functions used in the Smart Library Management System. It outlines how members interact with books to borrow and return them.

## Main Program

```
START PROGRAM

Create Member object
Create Book object

REPEAT
    Display menu:
        1. View Book
        2. Borrow Book
        3. Return Book
        4. Exit

    Read userChoice

    IF userChoice = 1 THEN
        Call Book.displayBook()

    ELSE IF userChoice = 2 THEN
        IF Book.available = true AND Member.borrowedCount < 5 THEN
            Call Member.borrowBook(Book)
            Display "Book borrowed successfully"
        ELSE
            Display "Cannot borrow book"
        END IF

    ELSE IF userChoice = 3 THEN
        IF Book.available = false THEN
            Call Member.returnBook(Book)
            Display "Book returned successfully"
        ELSE
            Display "Book is already available"
        END IF

    ELSE IF userChoice = 4 THEN
        Display "Exiting program"

    ELSE
        Display "Invalid option"
    END IF

UNTIL userChoice = 4

END PROGRAM
```
## Book Class Methods
```
FUNCTION displayBook()
    Display book title
    Display book author
    Display book availability
END FUNCTION
```
## Member Class Methods
```
FUNCTION borrowBook(Book)
    Set Book.available = false
    Increase borrowedCount by 1
END FUNCTION

FUNCTION returnBook(Book)
    Set Book.available = true
    Decrease borrowedCount by 1
END FUNCTION
```