The review is one of the feature that implemented. To use this the user has to login to the web page with valid credentials. If not have an account register, then you can login into the web page there you can see the search feature by searching with the options provided. on clicking, it displays the book details from the display on clicking on review you would be redirected to review.

In the review section you are able to view the details of the book that you had selected, you can rate the book from "1-5" and can also write your review on the book that you had selected. A user can give only one review for each book and another review cannot be given and we can also view the username, rating and review of other users that are provided for the book.

**Server Side:**

The review page is called using review route
After clicking on review present in display page, it is redirected to review.html along with the ISBN of the book that you have selected.

When the request is ‘POST’-

when the data is entered in the review page as mentioned in above description and click on submit it is stored in the database and it is retrieved to display in the review page from the review table in database and then the information is displayed in the form of a table.
When the request is ‘GET’-
the review page is 

**Database**
The attributes in the Review table are-

title
Username
rating
review


**User end**
In the user end by clicking on review in the book page redirects to the review page.

In this where we can see the details of the book that you had selected in the table format, below it there will be the stars provided for rating of the book and a text area is provided to provide a review or experience of the book.
A submit button is provided to submit all the content that you have entered.
