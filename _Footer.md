# Product Backlog

## Books

## US 01.01.01
As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).

| UseCaseName | AddMyBook |
| --- | --- |
| Participating Actors | Owner |
| Goals | Users/Owners list down the books they wish to lend |
| Trigger| Owner clicks on the add floating action button and it creates a fragment/activity for adding the book info |
| Exceptions | 1. Same ISBN already listed elsewhere |
| Rationale | Owners are allowed to lend books |
| Story Point | 2 |
| Risk Level | Low |

**Status:** Done

## US 01.02.01
As an owner, I want the book description by scanning it off the book (at least the ISBN).

| UseCaseName | AddMyBookDescription |
| --- | --- |
| Participating Actors | Owner |
| Goals | Owner wants to auto fill book description(atleast ISBN) text fields via scan of the book|
| Trigger| Owner clicks on the camera icon(button) to scan the book and get its description details which then he can add |
| Exceptions | 1. Invalid Scan |
| Rationale | Owners want a fast and convenient way to auto-fill the book description and ISBN |
| Story Point | 3 |
| Risk Level | High |

**Status:** Done

## US 01.03.01
As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed.

| UseCaseName | ViewBookStatus |
| --- | --- |
| Participating Actors | Owner/Borrower |
| Goals | See the book status on every book listing |
| Trigger| Make it a required field while adding books and updating this field when any updates happen on the book |
| Exceptions | 1. Conflicting status |
| Rationale | Owners want to know at a glance if the book is available for grabs or not  |
| Story Point | 2 |
| Risk Level | Medium |

**Status:** Done

## US 01.04.01
As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.

| UseCaseName | ViewMyListedBook |
| --- | --- |
| Participating Actors | Owner |
| Goals | The owner will be able to see the list of the books he/she listed including description, status, current borrower |
| Trigger| Click on booklist option on the bottom appbar which will lead to an actitivity containing a toggle button for viewing the book the user owns or the ones it borrowed |
| Exceptions |  |
| Rationale | Owners wants an organized way to see what books it has listed: description & status  |
| Story Point | 2 |
| Risk Level | low |

**Status:** Done

## US 01.05.01
As an owner, I want to view a list of all my books, filtered by status.

| UseCaseName | ViewMyListedBooksByFilter |
| --- | --- |
| Participating Actors | Owner |
| Goals | Show a list of books listed filtered by it status|
| Trigger| The owner clicks on a dropdown list and selects what status it wants the book list to be filtered by |
| Exceptions | 1. Show empty list if the status selected doesn't apply to any books in his/her list |
| Rationale | Owners wants to group books that fall under the same status and view it as a list |
| Story Point | 1 |
| Risk Level | low |

**Status:** Done

## US 01.06.01
As an owner, I want to view and edit a book description in my books.

| UseCaseName | View&EditMyBook |
| --- | --- |
| Participating Actors | Owner |
| Goals | The owner edits the book description in his/her book list |
| Trigger| The owner clicks on the book in the list to view and edit the book description |
| Exceptions | None |
| Rationale | Owners wants to view and be able to make changes to the book description |
| Story Point | 1 |
| Risk Level | low |

**Status:** Done

## US 01.07.01
As an owner, I want to delete a book in my books.

| UseCaseName | DeleteMyBook |
| --- | --- |
| Participating Actors | Owner |
| Goals | The owner deletes a book in his/her book list |
| Trigger| The owner does a long click on the book that he/she wants to delete to pop up a dialog for confirmation of the deletion |
| Exceptions | 1. Cannot be deleted if the book's status is borrowed (? verify this with other members) |
| Rationale | Owners wants to be able to delete books in his/her book list |
| Story Point | 1 |
| Risk Level | low |

**Status:** Done

## User Profile
## US 02.01.01
As an owner or borrower, I want a profile with a unique username and my contact information.

| UseCaseName | CreateProfile |
| --- | --- |
| Participating Actors |Owner, Borrower |
| Goals |User creates a user profile with a unique username and their contact info |
| Trigger|User will click on the register button on the login screen |
| Exceptions |1. System displays an error because username is already in use |
| Rationale |Every user needs to register and create a profile |
| Story Point |2 |
| Risk Level |Medium |

**Status:** Done

## US 02.02.01
As an owner or borrower, I want to edit the contact information in my profile.

| UseCaseName | EditContactInfo |
| --- | --- |
| Participating Actors |Owner, Borrower |
| Goals |Edit contact info. in profile|
| Trigger|User will click on the edit button on there profile page |
| Exceptions | |
| Rationale |User wants to be able to update contact information if needed |
| Story Point |3 |
| Risk Level |Low |

**Status:** Done

## US 02.03.01
As an owner or borrower, I want to retrieve and show the profile of a presented username.

| UseCaseName | ShowUserProfile |
| --- | --- |
| Participating Actors |Owner, Borrower |
| Goals | Retrieve and show the profile of a presented username |
| Trigger|User clicks on a username after searching them up on home screen |
| Exceptions |1. System displays an error because user does not exist |
| Rationale |User wants to be able to find another user and view their contact information |
| Story Point |1 |
| Risk Level |Low |

**Status:** Done

## Searching
## US 03.01.01
As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword.

| UseCaseName |SearchBooks  |
| --- | --- |
| Participating Actors |Borrower |
| Goals |Search all books that are not currently accepted or borrowed using a keyword |
| Trigger|When the user clicks on the search button, it takes you to a search page where you can see a list of books matching the keyword |
| Exceptions |System displays an error if there are no books or search with keyword failed |
| Rationale |Borrower wants to be able to search for available books |
| Story Point |1 |
| Risk Level |Low |

**Status:** Done 

## US 03.02.01
As a borrower, I want search results to show each book with its description, owner username, and status.

| UseCaseName | ViewSearchedBooks |
| --- | --- |
| Participating Actors |Borrower |
| Goals |View a list of searched books, each book with its description, owner username, and status |
| Trigger|When search button is pressed a query is sent to the database and it returns with a list of books |
| Exceptions | No books are available to display |
| Rationale |Borrower wants to see a list of books with searched keyword |
| Story Point |2 |
| Risk Level |Low |

**Status:** Done

## Requesting
## US 04.01.01
As a borrower, I want to request a book that is not currently accepted or borrowed.

| UseCaseName |RequestBook  |
| --- | --- |
| Participating Actors |Borrower |
| Goals |Request a book that is not currently accepted or borrowed |
| Trigger|When the user clicks on the book, it takes you to the description of it and there is a request button there. |
| Exceptions |System displays an error because book is not available (either accepted or borrowed)|
| Rationale |Owner wants to be able to request an available book |
| Story Point |2 |
| Risk Level |Low |

**Status:** Done

## US 04.02.01
As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status.

| UseCaseName | ViewRequestedBooks |
| --- | --- |
| Participating Actors |Borrower |
| Goals |View a list of books requested, each book with its description, owner username, and status |
| Trigger|On book list screen, click requested book tab. |
| Exceptions | |
| Rationale |Borrower has one place to see all the books they want and are waiting on being accepted. |
| Story Point |2 |
| Risk Level |Low |

**Status:** Done

## US 04.03.01
As an owner, I want to be notified of a request.

| UseCaseName |RequestNotification  |
| --- | --- |
| Participating Actors |Owner |
| Goals |Owner gets notified of a request  |
| Trigger|Screen notification |
| Exceptions | |
| Rationale |Owner will immediately know when a book they own is requested. They don't have to keep checking the app to find out. |
| Story Point |1 |
| Risk Level |Low |

**Status:** Done

## US 04.04.01
As an owner, I want to view all the requests on one of my books.

| UseCaseName | ViewBookRequests |
| --- | --- |
| Participating Actors |Owner |
| Goals |View all the requests on one book  |
| Trigger|Owner clicks on a book they own. |
| Exceptions | |
| Rationale |Owner can view requests on a book in a single list so they can pick which one to accept or decline. |
| Story Point |2 |
| Risk Level |Low |

**Status:** Done

## Accepting
## US 05.01.01
As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.)

| UseCaseName |AcceptRequest  |
| --- | --- |
| Participating Actors |Owner |
| Goals | Accept a request on a book |
| Trigger|Owner sees list of all requests on the book and clicks accept button on one of the requests |
| Exceptions | |
| Rationale |Owner can accept a request on a book |
| Story Point |1 |
| Risk Level |Low |

**Status:** Done

## US 05.02.01
As an owner, I want to decline a request on one of my books.

| UseCaseName |DeclineRequest  |
| --- | --- |
| Participating Actors |Owner |
| Goals |Decline a request on a book  |
| Trigger|Owner sees list of all requests on the book and clicks decline button on the request |
| Exceptions | |
| Rationale |Owner can decline a request |
| Story Point |1 |
| Risk Level |Low |

**Status:** Done

## US 05.03.01
As a borrower, I want to be notified of an accepted request.

| UseCaseName |AcceptedRequestNotification  |
| --- | --- |
| Participating Actors |Borrower |
| Goals |Borrower is notified of an accepted request  |
| Trigger|Screen notification |
| Exceptions | |
| Rationale |Borrower can immediately find out when their request has been accepted and doesn't have to keep checking app. |
| Story Point |1 |
| Risk Level |Medium |

**Status:** Done


## US 05.04.01
As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.

| UseCaseName |ViewAcceptedBooks  |
| --- | --- |
| Participating Actors |Borrower |
| Goals |View the list of books requested that are accepted, each book with its description, and owner username  |
| Trigger|On the home screen, click the requested tab then on filter click 'accepted'. |
| Exceptions | |
| Rationale |Borrower has quick access to see all books they want that have been accepted. |
| Story Point |2 |
| Risk Level |Low |

**Status:** Done


## Borrowing

## US 06.01.01
As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.

| UseCaseName | HandOverMyBook |
| --- | --- |
| Participating Actors | Owner |
| Goals | The owner can hand over a book to be borrowed and mark it down as borrowed |
| Trigger| The owner clicks on accept request and that opens a camera which then the user uses to scan the book which automatically gets marked as borrowed(status) on successful scan |
| Exceptions | 1. Invalid scan, try again |
| Rationale | Owners wants to hand over a book in a easy and convenient way |
| Story Point | 3 |
| Risk Level | High |

**Status:** Done


## US 06.02.01
As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.

| UseCaseName | ConfirmBookBorrowed |
| --- | --- |
| Participating Actors | Borrower |
| Goals | The borrower confirms that he/she has successfully borrowed the book |
| Trigger| On an accepted book request, the borrower will click confirmation button that will generate a camera which then the borrower can use to scan and confirm it as borrowed |
| Exceptions | 1. Invalid scan, try again |
| Rationale | Borrower wants a convenient way to make a confirmation upon receiving the book |
| Story Point | 3 |
| Risk Level | High |

**Status:** Done

## US 06.03.01
As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. 

| UseCaseName | BorrowedBookList |
| --- | --- |
| Participating Actors | Borrower |
| Goals | The Borrower will be able to see the list of the books he/she borrowed including description & owner username |
| Trigger | Click on booklist option on the bottom appbar which will lead to an actitivity containing a toggle button for viewing the book the user owns or the ones it borrowed |
| Exceptions |  |
| Rationale | Borrower wants an organized way to see what books it has borrowed: description & owner username  |
| Story Point | 2 |
| Risk Level | low |

**Status:** Done


## Returning

## US 07.01.01
As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.

| UseCaseName | ReturnABook|
| --- | --- |
| Participating Actors | Borrower |
| Goals | The Borrower returns a book to be borrowed and update status as available |
| Trigger| The borrower clicks on return book button and that opens a camera which then the user uses to scan the book which automatically gets marked as available(status) on successful scan --> _**Tell the team about this design idea**_|
| Exceptions | 1. Invalid scan, try again |
| Rationale | Borrowers wants to return a book in a easy and convenient way |
| Story Point | 3 |
| Risk Level | High |

**Status:** Done


## US 07.02.01
As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.

| UseCaseName | ConfirmAReturnedBook |
| --- | --- |
| Participating Actors | Owner |
| Goals | The owner confirms a book has been returned |
| Trigger| After a book is returned, the owner will click confirmation button that will generate a camera which then the owner can use to scan and confirm it as returned --> _**Tell the team about this design idea**_|
| Exceptions | 1. Invalid scan, try again |
| Rationale |Owners wants to confirm a book as returned in a easy and convenient way |
| Story Point | 3 |
| Risk Level | High |

**Status:** Done

## Photographs

## US 08.01.01
As an owner, I want to optionally attach a photograph to a book of mine.

| UseCaseName | AttachBookPicture(optional) |
| --- | --- |
| Participating Actors | Owner |
| Goals | Owner adds a picture of its book |
| Trigger| Owner click the add image icon to upload/take a picture while filling up the details of the book to be added |
| Exceptions | 1. Too large size picture or improper format |
| Rationale | Owner might want to add a picture of its book |
| Story Point | 2 |
| Risk Level |Low|

**Status:** Done

## US 08.02.01
As an owner, I want to delete any attached photograph for a book of mine.

| UseCaseName | DeleteBookPicture |
| --- | --- |
| Participating Actors | Owner |
| Goals | Owner deletes a attached picture of its book |
| Trigger| Owner click the delete/remove image button to delete it |
| Exceptions |  |
| Rationale | Owner might want to delete a picture of its book |
| Story Point | 1 |
| Risk Level |Low|

**Status:** Done

## US 08.03.01
As an owner or borrower, I want to view any attached photograph for a book.

| UseCaseName | ViewBookPicture |
| --- | --- |
| Participating Actors | Owner, Borrower |
| Goals | User views a attached picture of a book |
| Trigger| User click on the picture of a book to view the picture |
| Exceptions |  |
| Rationale | User might want to view the picture of the book |
| Story Point | 1 |
| Risk Level |Low|
## Location
## US 09.01.01
As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.

**Status:** Done

| UseCaseName | GiveGeolocation |
| --- | --- |
| Participating Actors |Owner |
| Goals |Specify a geo location on a map of where to receive a book when accepted a request on a book |
| Trigger|Click on confirm button when choosing location. |
| Exceptions | |
| Rationale |Owner can quickly send the specific location of where to pick up book |
| Story Point |2 |
| Risk Level |High|

**Status:** Done 

## US 09.02.01
As a borrower, I want to view the geo location of where to receive a book I will be borrowing.

| UseCaseName | ViewGeolocation |
| --- | --- |
| Participating Actors |Borrower |
| Goals |View the geo location of where to receive a book |
| Trigger|View message from owner. |
| Exceptions | |
| Rationale |Borrower can quickly view where the pickup location is and see how far to go. |
| Story Point |2 |
| Risk Level |High |

**Status:** Done 

# Sprints (Uptil HalfWayCheckPoint)
The following images are for our sprints. <br />**A little info to follow better:** <br /> <br />  **work in progress** -> under this label are the things we have decided to do for the current sprint and we have a person assigned for each task. 


Person abbreviation in Trello: <br /> **SK** - Saadman Islam Khan (saadmani) <br /> **SD** - Smriti Dhiman (sdhiman)<br />  **IZ** - Ivan Zhang (yzhang24) <br /> **DS** - Daniel Sunderman (dsunderm) <br /> **ZT** - Zijie Tan (ztan4)<br />  **YC** - Yuxi Chen (yuxi11)


## Sprint #1 (1 week long)

![Sprint #1](https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/sprint%231.png)

## Sprint #2 ( 1 week long)

![Sprint #2](https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/Sprint%232.png)

## Sprint #3 ( 3 Days long)

![Sprint #3a](https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/sprint%233(a).png)

### Sprint #3 - Continued

![Sprint #3b]( https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/sprint%233(b).png)

# Sprints (After Halfway CheckPoint)

## Sprint #4 

![Sprint #4]( https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/Sprint%231(after%20halfway).png)

## Sprint #5 
![Sprint #5] (https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/Sprint%232(After%20halfway).png)

## Sprint #6
![Sprint #6] (https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/sprint%233AfterHalfWay%20(2).png)

## Sprint #7 
![Sprint #7] (https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/sprint%234AfterHalfWay%20(2).png)

## Sprint #8a
![Sprint #8a] (https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/Sprint5(After%20haflway.png)

## Sprint #8b
![Sprint #8b] (https://github.com/CMPUT301F20T10/iBook/blob/main/sprintImages/sprint5b%20after%20halfway.png)








