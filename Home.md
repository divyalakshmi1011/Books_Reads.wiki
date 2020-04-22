Welcome to the Books_Reads wiki!
**Search:**

When a user gets logged into website, the user can search books in the following way:
* There will be a dropdown button to select one of the options from isbn number, title of the book, author, year of publication.
* If nothing is selected, the users will get a message “Select an attribute”.
* After selecting on one the attributes, the user can search accordingly in the search box and select a book.
* While searching, suggestions will be displayed to users.
* For example, if the user wants to search by year of publication, he will get all the books published in that year and the user has to select one book among them.
* If the user gives any invalid year or book name or isbn number or author name, the user will get a message “Give valid information”.

**Book Page:**

When the user clicks on the particular book result  from the search results, then it redirects to /bookpage where the details method gets executed. In this method:
* Firstly, get the isbn number from the book result.
* Query the books table from the database for the isbn related details.
* Display the details of the isbn on the web page by rendering to bookpage.html.
* If there are any reviews related to that isbn in the review table in the database then those details also get displayed on the bookpage.


**Review submission:**
On the book page, users should be able to submit a review: consisting of a rating on a scale of 1 to 5, as well as a text component to the review where the user can write their opinion about a book. Users should not be able to submit multiple reviews for the same book.
* Create a hyperlink on the book page which navigates to the review page.
* Check if the user already submitted review on the book  and display results:
 1. If the user submitted the review for the book: display that the user already submitted the review.
 2.  If review is not submitted for that particular book: display user the review page with the form(consisting of a rating on a scale of 1 to 5, as well as a text component )
* Create a review table with ISBN, username, rating, review_txt columns. Whenever the user submits the review a row of the review details must be appended.
