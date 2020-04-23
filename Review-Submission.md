### **Design:**

* On the book page, users should be able to submit a review by clicking on a hyperlink directed to rating page.
* On rating page, there will be a rating on a scale of 1 to 5, as well as a text component to the review where the user 
can write their opinion about a book.
* If the user already submitted the review throw a error message that "Review already submitted."

### **Implementation:**

* Create a hyperlink on the book page which navigates to the review page via "/review".
* Check if the user already submitted review on the book  and display results: 

      1. If the user submitted the review for the book: display that the user already submitted the review.

      2. If review is not submitted for that particular book: display user the review page with the form(consisting of a 
         rating on a scale of 1 to 5, as well as a text component)

* Create a review table with ISBN, username, rating, review_txt columns. Whenever the user submits the review a row of the review details must be appended.
* In the '/review' URI of application.py, the following steps are implemented:
  1. The user validity to review a particular book.
  2. Extraction of review and rating details from browser.
  3. Insertion of review and rating data into the review table.
### **Testing:**
* Test case to check whether data is inserted into the table.
* Test case to retrieve rating and review from the browser.
* Test case to check whether user is able to submit the reviews.