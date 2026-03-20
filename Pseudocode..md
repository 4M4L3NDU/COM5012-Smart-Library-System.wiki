### The following pseudocode describes the main program flow and the key functions used in the Smart Library Management System. It outlines how members interact with books to borrow and return them.

# Pseudocode – Version 1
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
# Pseudocode – Version 2

## Overview
This pseudocode reflects the enhanced Smart Library System design. Version 2 includes ISBN-based borrowing and returning, additional classes, input validation, loan tracking, and improved user interaction.

## Main Program

```
START

CREATE Library object  
CREATE Member object  
CREATE Librarian object  

ADD sample books to Library using Librarian  

REPEAT until user chooses Exit

    DISPLAY system title
    DISPLAY logged in member details
    DISPLAY librarian details
    DISPLAY menu options:
        1. View Books
        2. Borrow Book by ISBN
        3. Return Book by ISBN
        4. Add Book
        5. Search Book by Title
        6. Display Member Info
        7. Display Librarian Info
        8. View Loan Records
        9. Exit

    INPUT choice

    IF choice is invalid
        DISPLAY error message
        CONTINUE

    IF choice = 1
        DISPLAY all books

    ELSE IF choice = 2
        DISPLAY all books
        INPUT ISBN
        SEARCH for book by ISBN

        IF book exists
            IF book is available AND member has borrowed fewer than 5 books
                MEMBER borrows book
                CREATE Loan record
                ADD Loan to Library
            ELSE
                DISPLAY borrow failed message
            ENDIF
        ELSE
            DISPLAY book not found message
        ENDIF

    ELSE IF choice = 3
        DISPLAY all books
        INPUT ISBN
        SEARCH for book by ISBN

        IF book exists
            CHECK if member has active loan for that ISBN

            IF member does not have active loan
                DISPLAY "You did not borrow this book"
            ELSE
                MEMBER returns book
                MARK matching loan as returned
            ENDIF
        ELSE
            DISPLAY book not found message
        ENDIF

    ELSE IF choice = 4
        INPUT title
        INPUT author
        INPUT ISBN

        IF any field is empty
            DISPLAY error message
        ELSE IF ISBN already exists
            DISPLAY duplicate ISBN message
        ELSE
            LIBRARIAN adds book to Library
        ENDIF

    ELSE IF choice = 5
        INPUT title

        IF title is empty
            DISPLAY error message
        ELSE
            SEARCH for book by title

            IF found
                DISPLAY book details
            ELSE
                DISPLAY not found message
            ENDIF
        ENDIF

    ELSE IF choice = 6
        DISPLAY member details

    ELSE IF choice = 7
        DISPLAY librarian details

    ELSE IF choice = 8
        DISPLAY all loan records

    ELSE IF choice = 9
        DISPLAY exit message

END REPEAT

STOP
```

## Member Class

### Borrow Book
```
IF borrowedBooks >= 5
    DISPLAY limit reached message
ELSE IF book status is "Available"
    SET book status to "Borrowed"
    INCREMENT borrowedBooks
    DISPLAY success message
ELSE
    DISPLAY unavailable message
ENDIF
```
### Return Book
```
IF book status is "Borrowed"
    SET book status to "Available"
    DECREMENT borrowedBooks
    DISPLAY success message
ELSE
    DISPLAY already available message
ENDIF
```
## Librarian Class

### Add Book to Library
```
CALL Library.addBook(book)
DISPLAY confirmation message
```
## Library Class

### Search Book by Title
```
FOR each book in books
    IF book title matches input title
        RETURN index
    ENDIF
END FOR
RETURN -1
```
### Search Book by ISBN
```
FOR each book in books
    IF book ISBN matches input ISBN
        RETURN index
    ENDIF
END FOR
RETURN -1
```
### Mark Loan as Returned
```
FOR each loan in loans
    IF loan ISBN matches input ISBN
       AND loan memberID matches input memberID
       AND loan is not already returned
        MARK loan as returned
        DISPLAY success message
        RETURN
    ENDIF
END FOR

DISPLAY no matching loan found message
```

### Check Active Loan
```
FOR each loan in loans
    IF loan ISBN matches input ISBN
       AND loan memberID matches input memberID
       AND loan is not returned
        RETURN true
    ENDIF
END FOR

RETURN false
```