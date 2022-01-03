This Tech Talk will focus on creating an SQLite Database using SQLAlchemy framework. 

[Model](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L25).  The foundations of database are defining a Table and building Create, Read, Update Delete (CRUD) operations.  
* A "Table" is a Data Structure within a Database.  
* A "Table" definition in Python/SQLAlchemy is manifested with a "Class" in Python.
* A Class is the combination of many data structures (ie list + dictionary),  
* A Class has many Functions (see def indents inside Python Class
* A Class inherits code and functionality of packages (see [class Users(db.Model)](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L30)). 

Review this code to understand concepts so far...
1. Model Defining the [Table](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L25) Class
2. Model [Testing and Initial Setup](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L84)
3. Model Defining function to support [CRUD operations](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L40-L81) 
4. Control Methods for [Create](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py#L63-L113), [Read](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py#L63-L113), [Update](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py#L63-L113), [Delete](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py#L63-L113) or Alternative [CRUD API definitions ](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/app_crud.py#L138-L189)
5. View Here is a [runtime](https://csp.nighthawkcodingsociety.com/crud/) showing off some CRUD. All the MVC code is show at the bottom of this page.

To get started with databases, perhaps you can simply try to get some Database Code running in your project.  Then you could try to define a new Table in you database.  After pulling code, you will need to Init your database and table by running the [Tester Method](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L121).

[Flask SQLAlchemy reference](https://flask-sqlalchemy.palletsprojects.com/en/2.x/#user-guide)