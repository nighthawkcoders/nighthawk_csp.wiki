Student BOF review.  Technical Officer is responsible.

 This Tech Talk will focus on interactions between frontend Javascript and backend Python.  Including the introduction of SQLite databases.

Tools like Ajax, Fetch, or Axios allow loading information between JavaScript and backend to occur without waiting for result, an asynchronously operation.  Another benefit of fetch and JavaScript is to allow a page update without a page refresh.  Together, this will give the feel of professional transitions in the page and at the same time making server/persistent content without pausing the client.

In this example, we will use  and return result from a Search of SQLite data.

Accessing data that is persistent is divided into MVC...
1. [Model](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L158-L165) has a function is where we retrieve data. [Model Definition](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L25) has a Class where we define and store data in a Table (Python/SQLite).  This includes Filtering and returning dictionary data from the Database.  Details on Model definition will be a future Tech Talk. 
2. [View](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/search.html) is where we a form to search the data (HTML/JavaScript).  The Javascript includes a fetch for sending data from User to Backend.  [ BootStrap infused HTML](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/search.html#L12), [JavaScript Fetch](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/search.html#L49), and dynamically building [result Container](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/search.html#L76).
3. [Control](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py) is where we set up routes and direct traffic between Model and View.   Receiving request header, formatting response JSON, and handling success/errors are responsibilities of control.

[Runtime](https://csp.nighthawkcodingsociety.com/crud/search/) is a search box.  
* [Pressing](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/templates/crud/crud.html#L76-L77) Search button and leaving search box is empty will return all the data.
* Entering a string and pressing Search button will look for partial match in database, filter is looking for result in either  name and email.  
* Result area is under Search Box.  This area is cleared between each search.

Useful tool: [Download Sqlite3](https://www.sqlite.org/download.html)