### Design
1. To start with the search option for the user, after he logs in. We want to provide him a search option with the selected drop-down with options like isbn, title, author and year and textbox to enter the string he wants to search with. 
1. From the above-selected option, the search will look up from the database based on the drop-down option selected.
1. After the search is successful (If the search matches with any of the books in the database), below it, a list of books is displayed with isbn values.
1. If the search string doesn't matchbooks in the database, we will redirect to page/send a message with no matches found.

### Steps to implement the Search
* API route: /
* GET and POST methods
* GET - render the page with a search option for the user, no books displayed in it.
* POST - do the search with text provided by the user. (perform the DB operation here, using LIKE) Books will be displayed based on the search string


### Testing
The [unittest](https://docs.python.org/3/library/unittest.html) testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, the unit test supports some important concepts in an object-oriented way
