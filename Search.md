### Design
1. To start with the search option for the user, after he logs in. We want to provide him a search option with the selected drop-down with options like isbn, title, author and year and textbox to enter the string he wants to search with. 
1. From the above-selected option, the search will look up from the database based on the drop-down option selected.
1. After the search is successful (If the search matches with any of the books in the database), below it, a list of books is displayed with isbn values.
1. If the search string doesn't matchbooks in the database, we will redirect to page/send a message with no matches found.

### Steps to implement the Search
* API route: /books
* GET and POST methods
* GET - render the page with a search option for the user, no books displayed in it.
* POST - do the search with text provided by the user. (perform the DB operation here, using LIKE) Books will be displayed based on search string


### Testing
The [unittest](https://docs.python.org/3/library/unittest.html) testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, the unit test supports some important concepts in an object-oriented way:

**test fixture**

A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.

**test case**

A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. unittest provides a base class, TestCase, which may be used to create new test cases.

**test suite**

A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.

**test runner**

A test runner is a component that orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.