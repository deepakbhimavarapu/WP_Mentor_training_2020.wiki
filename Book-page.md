### Design
1. This task is an extension of the previous task. After the search results are populated in the table-wise.
1. If the users select any book with isbn number displayed in the table, it will redirect to a new page that has details of books like isbn, title, author and year of the book.
1. From the book isbn, we will have an API call to Goodreads which has the information about the reviews, feedback of the book.

### Steps to implement the Book Page
* API route: /books, it takes a parameter isbn
* GET method
* GET - render the page with book information by querying the database by isbn number

### Functionality 
* [book_details](https://github.com/deepakbhimavarapu/WP_Mentor_training_2020/blob/a1da6d33d9a757232db2fd9c0bfe8b555e921947/WP/Project%201/Test/project1/application.py#L124)() is the function which implements GET method.
* The route for the function is /books?isbn=ISBN.
* Querying the database for book details like author, title and year.
* Rendering these details to book_detail.html page by passing book as a parameter using jinja templates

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