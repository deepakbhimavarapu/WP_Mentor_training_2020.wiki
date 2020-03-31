### Design
1. This task is an extension of the previous task. After the search results are populated in the table-wise. ISBN column of the table will have hyperlinks in format "/books?ISBN=isbn_no".
1. If the users select any book with ISBN number displayed in the table, it will redirect to a new page that has details of books like ISBN, title, author and year of the book.

### Steps to implement the Book Page
* API route: /books, it takes a parameter ISBN
* GET method
* GET - render the page with book information by querying the database by ISBN number

### Functionality 
* The route for the function is /books?isbn=ISBN and it redirects to book_details() with URI "/books".
* In book_details() Query the database for book details like author, title, year and reviews based on the ISBN parameter in the URL.
* Rendering these details to book_detail.html page bypassing book as a parameter using jinja templates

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