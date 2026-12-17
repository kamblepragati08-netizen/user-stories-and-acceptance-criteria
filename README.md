#assignment 2
# user-stories-and-acceptance-criteria
online library management system
#stakeholders
- student
- librarian
- admin
#**user stories**
## STUDENT
# US-1
as a student,i want to register an accout,so that i can access library service
# US-2
As a student, I want to log in to the system, so that I can access my personal account.
# US-3
As a student, I want to search books by title, so that I can easily find the required book.
# US-4
As a student, I want to search books by author name, so that I can find books written by a particular author.
# US-5
As a student, I want to check book availability, so that I know whether a book can be borrowed.
# US-6
As a student, I want to view my borrowed books, so that I can track my borrowing details.
# US-7
As a student, I want to check the due date of borrowed books, so that I can return them on time
## LIBRARY
# US-1
As a library member, I want to register in the system, so that I can become an authorized library user.
# US-2
As a library member, I want to update my profile, so that my personal information remains correct.
# US-3
As a library member, I want to search books by category, so that I can find books of my interest.
# us-4
As a library member, I want to view available books, so that I can select books for borrowing.
# us-5
As a library member, I want to view my borrowing history, so that I can track previously borrowed books.
# us-6
As a library member, I want to receive due-date reminders, so that I can return borrowed books on time.
## admin
#  us-1
As an admin, I want to log in to the system, so that I can securely access the administration panel.
# us-2
As an admin, I want to add new librarian accounts, so that librarians can manage library operations.
# us-3
As an admin, I want to manage student accounts, so that only authorized students can use library services.
# us-4
As an admin, I want to update user information, so that library records remain accurate.
# us-5
As an admin, I want to view library reports, so that I can monitor overall library activities.
# us-6
As an admin, I want to manage user access permissions, so that the system remains secure.


# 1. Admin User Stories
# Story 1: Admin Login

As an admin, I want to log in to the system, so that I can securely access the administration panel.
- Given the admin has a registered account,
- When the admin enters valid login credentials,
- Then the system should allow access to the admin dashboard.
# Story 2: Add Librarian Accounts

As an admin, I want to add new librarian accounts, so that librarians can manage library operations.
- Given the admin is logged in,
- When the admin enters valid librarian details and clicks Add,
- Then a new librarian account should be created.
# Story 3: Manage Student Accounts

As an admin, I want to manage student accounts, so that only authorized students can use library services.
- Given the admin is logged in,
- When the admin creates, updates or disables a student account,
- Then the system should save the changes successfully.
# Story 4: Update User Information

As an admin, I want to update user information, so that library records remain accurate.
- Given the user account already exists,
- When the admin edits the user's information and saves it,
- Then the updated information should be displayed.
# Story 5: View Library Reports

As an admin, I want to view library reports, so that I can monitor overall library activities.
- Given the admin is logged in,
- When the admin opens the Reports section,
- Then the system should display library activity reports.
# Story 6: Manage User Access Permissions

As an admin, I want to manage user access permissions, so that the system remains secure.
- Given the admin is logged in,
- When the admin changes a user's access permission,
- Then the system should update the user's access rights.
## 2. Librarian User Stories
# Story 1: Add New Books

As a librarian, I want to add new books, so that new books become available in the library.
- Given the librarian is logged in,
- When the librarian enters valid book details,
- Then the new book should be added to the book catalogue.
# Story 2: Update Book Details

As a librarian, I want to update book details, so that book information remains accurate.
- Given a book already exists,
- When the librarian updates its details,
- Then the system should save the updated information.
# Story 3: Delete Book Records

As a librarian, I want to delete book records, so that outdated book information can be removed.
- Given a book record exists,
- When the librarian selects the book and confirms deletion,
- Then the book record should be removed from the catalogue.
# Story 4: Issue Books

As a librarian, I want to issue books to students, so that students can borrow books.
- Given a student is registered and the book is available,
- When the librarian issues the book,
- Then the system should record the issue date and due date.
# Story 5: Accept Returned Books

As a librarian, I want to accept returned books, so that books become available for other users.
- Given a book has been issued to a student,
- When the librarian records its return,
- Then the book status should change to Available.
# Story 6: View Overdue Books

As a librarian, I want to view overdue books, so that I can remind members to return books on time.
- Given some books have passed their due dates,
- When the librarian opens the Overdue Books section,
- Then the system should display all overdue book records.
# Story 7: Maintain Book Issue and Return Records

As a librarian, I want to maintain book issue and return records, so that all library transactions are properly managed.
- Given book issue and return transactions exist,
- When the librarian views the transaction records,
- Then the system should display correct issue and return details.
## 3. Student User Stories
# Story 1: Student Registration

As a student, I want to register an account, so that I can access library services.
- Given the student is not registered,
- When the student enters valid registration details,
- Then the system should create a new student account.
# Story 2: Student Login

As a student, I want to log in to the system, so that I can access my personal account.
- Given the student has a registered account,
- When the student enters valid login credentials,
- Then the system should open the student dashboard.
# Story 3: Search Books by Title

As a student, I want to search books by title, so that I can easily find the required book.
- Given books are available in the catalogue,
- When the student enters a book title,
- Then the system should display matching books.
   # Story 4: Search Books by Author

As a student, I want to search books by author name, so that I can find books written by a particular author.
- Given the book catalogue contains author information,
- When the student enters an author name,
- Then the system should display books written by that author.
# Story 5: Check Book Availability

As a student, I want to check book availability, so that I know whether a book can be borrowed.
- Given a book exists in the catalogue,
- When the student checks its availability,
- Then the system should display its current status.
# Story 6: View Borrowed Books

As a student, I want to view my borrowed books, so that I can track my borrowing details.
- Given the student has borrowed books,
- When the student opens My Borrowed Books,
- Then the system should display all currently borrowed books.
# Story 7: Check Due Date

As a student, I want to check the due date of borrowed books, so that I can return them on time.
- Given the student has borrowed a book,
- When the student views the book details,
- Then the system should display the correct return due date.  
