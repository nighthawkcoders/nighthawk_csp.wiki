# Vocabulary, Pre-requisite, References:
### [Big Idea 3 ](https://apclassroom.collegeboard.org/103/home?unit=3)
### [SQL Query](https://www.w3schools.com/sql/sql_select.asp)
### [Object Oriented Programming - Python Classes and Objects](https://www.w3schools.com/python/python_classes.asp)
### [Python Functions](https://www.w3schools.com/python/python_functions.asp)
### [JavaScript Functions](https://www.w3schools.com/js/js_functions.asp)
### [Python Databases](https://www.tutorialspoint.com/sqlalchemy/index.htm)


# Topics and Purpose
To assist in understanding search and procedures (Big Idea 3.11, 3.12, 3.13), Tech Talk 4 will now be shared with all.  This talk was formerly shared with Technical Officers.  Between Technica1 Officers and Teachers it is time to learn this material and to have a Resolute mindset in mastering this material. TT4 is focused on Database CRUD and Search and is a provided example in this CSP course project.
 
1. Calling and Developing Python Class, Procedures (aka def) and using Objects will be illustrated in the Database definition, queries, and search.  Additionally, each Student needs to understand that a database is a structure that qualifies for one of the College Board Create Task requirements (i.e, List).
1. [HTML forms and action](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/crud.html#L76-L77) allow user input to be passed to [Python control functions](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py#L27-L35) (aka def). Python control functions will pass user input to [Database model function](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py#L37).  Database model functions will [return results](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L30-L35) to [Python control ](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py#L38)functions, which then [reloads HTML forms](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py#L23) with data updates as parameters.
1. JavaScript Procedures (aka function) will enable passing [user inputs to search procedures](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/search.html#L41-L57) asynchronously through fetch, also JavaScript will receive [return values](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/search.html#L75-L81) (JSON) as a result.
1. SQLAlchemy framework provides standards for Developing a Database, this is by developing a [Class](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L12-L19) and [multiple procedures](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L30-L50) to interact with the Database.
1. SQL Query with ["Order By"](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/sql.py#L31-L33) enables data to be returned in an ordered lists.   This list will enable us to test a future procedure which performs a binary search 



# Code Table
The CRUD Blueprint is a collection of Python and HTML files.  These files are a used to support Frontend (HTML, JavaScript) and Backend (Python, SQLALchemy).  Together these files allow user to store and retrieve data.
  <table>
    <tr>
      <th>CRUD</th>
      <th>Model</th>
      <th>View 1</th>
      <th>View 2</th>
      <th>Control</th>
      <th>Query</th>
    </tr>
    <tr>
      <td><a href="https://github.com/nighthawkcoders/nighthawk_csp/tree/master/crud" target="_blank">Blueprint</a></td>
      <td><a href="https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py" target="_blank">Database</a></td>
      <td><a href="https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/crud.html" target="_blank">CRUD Actions</a></td>
      <td><a href="https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/search.html" target="_blank">Search</a></td>
      <td><a href="https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py" target="_blank">Routes/HTML</a></td>
      <td><a href="https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/sql.py" target="_blank">SQL</a></td>
    </tr>
  </table>


# Challenges
1. Spend some time in JavaScript writing code that formats the results of Search, utilize the other columns in the output.
1. Spend some time learning Procedures, Parameters, and Return values by working in the sql.py file.  Try to write native SQL select statements in procedures (def) that provide similar inputs (parameters) and outputs (return values) as provided SQL alchemy functions.
1. Develop a procedure that Reorders/Sorts the main listing of the database when clicking on the column heading.  This would require engineer to develop and call procedures that reorder the data.
1. Look at Bootstrap Navbars, consider adding Search Navbar to your site.  Utilize the provided database and functionality to get Search working.  As more advanced step, produce Database search results that can be used to Navigate elsewhere in the site.
1. Ultimately you will need to search a single record in a sorted list.  This would be with a binary algorithm.

