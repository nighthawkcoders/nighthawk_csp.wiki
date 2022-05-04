[Python Markdown](https://python-markdown.github.io/reference/) is intended to be a python library module used by various projects to convert Markdown syntax into HTML.

To use markdown as a module:  
import markdown  
html = markdown.markdown(your_text_string)  

### [model.py](https://github.com/nighthawkcoders/pages_python/blob/main/cruddy/model.py#L12-L47)

```python

# Define the Users Notes with a relationship to Users within the model
# Relationships are expressed with the relationship() function. However the foreign key has to be separately declared with the ForeignKey class.
# A Foreign key is a column that creates a relationship between two tables. The purpose of the Foreign key is to maintain data integrity and allow navigation between two different instances of an entity. It acts as a cross-reference between two tables as it references the primary key of another table(Users in our case). Every relationship in the database should be supported by a foreign key.

class Notes(db.Model):
    __tablename__ = 'notes'
    # define the Notes schema
    id = db.Column(db.Integer, primary_key=True)
    note = db.Column(db.Text, unique=False, nullable=False)
    userID = db.Column(db.Integer, db.ForeignKey('users.userID')) 

    # returns a string representation of object, similar to java toString()
    def __repr__(self):
        return "Notes(" + str(self.id) + "," + self.note + "," + str(self.userID) + ")"

    # CRUD read converts self to dictionary
    # returns dictionary
    def read(self):
        return {
            "id": self.id,
            "note": self.note,
            "userID": self.userID
        }


# Define the Users table within the model
# -- Object Relational Mapping (ORM) is the key concept of SQLAlchemy
# -- a.) db.Model is like an inner layer of the onion in ORM
# -- b.) Users represents data we want to store, something that is built on db.Model
# -- c.) SQLAlchemy ORM is layer on top of SQLAlchemy Core, then SQLAlchemy engine, SQL
class Users(UserMixin, db.Model):
    __tablename__ = 'users'
    # define the Users schema
    # A primary key constrain is a column or group of columns that uniquely identifies every row in the table
    userID = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(255), unique=False, nullable=False)
    email = db.Column(db.String(255), unique=True, nullable=False)
    password = db.Column(db.String(255), unique=False, nullable=False)
    phone = db.Column(db.String(255), unique=False, nullable=False)
    notes = db.relationship("Notes", cascade='all, delete', backref='users', lazy=True) #lazy defines when SQLAlchemy will load the data  
from the database: 'select' / True (which is the default, but explicit is better than implicit) means that SQLAlchemy  
will load the data as necessary in one go using a standard select statement.  


```

### [app_notes.py](https://github.com/nighthawkcoders/pages_python/blob/main/notey/app_notes.py)
```python

import markdown
from flask import Blueprint, render_template
from flask_login import login_required, current_user
from cruddy.query import user_by_id

# blueprint defaults https://flask.palletsprojects.com/en/2.0.x/api/#blueprint-objects
app_notes = Blueprint('notes', __name__,
                      url_prefix='/notes',
                      template_folder='templates/notey/',
                      static_folder='static',
                      static_url_path='static')


@app_notes.route('/notes')
@login_required
def notes():
    # defaults are empty, in case user data not found
    user = ""
    list_notes = []

    # grab user database  object based on current login
    uo = user_by_id(current_user.userID)

    # if user object is found
    if uo is not None:
        user = uo.read()                                    # extract user record (Dictionary)
        for note in uo.notes:                               # loop through each user note
            note = note.read()                              # extract note record (Dictionary)
            note['note'] = markdown.markdown(note['note'])  # convert markdown to html
            list_notes.append(note)                         # prepare note list for render_template
        if list_notes is not None:
            list_notes.reverse()
    # render user and note data in reverse chronological order
    return render_template('notes.html', user=user, notes=list_notes)


# Preserve redirect after login to go to intended next page
next_page = None
```

