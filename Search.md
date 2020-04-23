# Design:
When a user gets logged into website, the user can search books in the following way:
* The user will see a drop down box and user should select one of the options from isbn number, title of the book, author.
* After selecting on one the options, the user can search accordingly in the search box and press search button where user can see a books.
# Implementation:
* There will a drop drop box having isbn number, title of the book, author as its options and users can select one of the options.
* There will be search box at the bottom of the drop down box. If the user selects isbn number, then the place holder of the search box will be "given an isbn number".
* The place holder changes accordingly to the option selected by the user.
* As soon as the user searches and click on the search button, the user will be redirected to "/search" page, where user can see the books.

# Testing:
* Test case to check if one of the options from the drop down box is selected or not. If not "select a valid option" message has to be displayed.
* Test case to check if the user has given valid information. Else, user should get a message “Give valid information”.
