# 
## Hashing Passwords With Werkzeug

Any time you want to login to a website/app, you need a password. It's very important not to store passwords as-is in a database, instead you need to do something called hashing which converts the password into a hash which is a big long string of text and characters.

Hashing is the process of scrambling raw information to the extent that it cannot reproduce it back to its original form. It takes a piece of information and passes it through a function that performs mathematical operations on the plaintext. This function is called the hash function, and the output is called the hash value/digest. Hashing is nearly impossible to revert, so if hackers get a hold of a database with hashed passwords, hash decoding is a futile task.  

<img width="520" alt="image" src="https://user-images.githubusercontent.com/88572244/161413976-32b5db62-56f4-4453-99c6-658bfbb995d1.png">

The Secure Hash Algorithm(SHA) with a digest size of 256 bits, or the SHA 256 algorithm, is one of the most widely used hash algorithms. While there are other variants, SHA 256 has been at the forefront of real-world applications.

**Werkzeug is a comprehensive WSGI web application library. It is a WSGI toolkit that implements requests, response objects, and utility functions. This enables a web frame to be built on it. The Flask framework uses Werkzeug as one of its bases.**

werkzeug.security methods generate_password_hash to create a hashed/encrypted password and, check_password_hash to check the hashed password

[model.py](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/crud/model.py#L76-L85)

```python

from werkzeug.security import generate_password_hash, check_password_hash

 # set password method is used to create encrypted password
    def set_password(self, password):
        """Create hashed password."""
        self.password = generate_password_hash(password, method='sha256')

    # check password to check versus encrypted password
    def is_password_match(self, password):
        """Check hashed password."""
        result = check_password_hash(self.password, password)
        return result
```

# 
## Flask_ Login
### Flask-Login provides user session management for Flask. It handles the common tasks of logging in, logging out, and remembering your users’ sessions over extended periods of time. 
 
```python
# __init__.py

from flask_login import LoginManager

# The most important part of an application that uses Flask-Login is the LoginManager class.
# You should create one for your application like this:  
# Setup LoginManager object (app)
login_manager = LoginManager()

# The login manager contains the code that lets your application and Flask-Login work together, 
# such as how to load a user from an ID,  where to send users when they need to log in, and the like.  
# Once the actual application object has been created, you can configure it for login with:

login_manager.init_app(app)

```


```python

from flask_login import UserMixin
# from flask_login import current_user, login_user, logout_user
from __init__ import app, db


# this function is needed for Flask-Login to work.
@login_manager.user_loader
def model_user_loader(user_id):
    """Check if user is logged-in on every page load."""
    if user_id is not None:
        return Users.query.get(user_id)
    return None

```
```python

from flask_login import current_user, login_user, logout_user

# check for user in database
def is_user(email, password):
    # query email and return user record
    user_record = user_by_email(email)
    # if user record found, check if password is correct
    return user_record and Users.is_password_match(user_record, password)


# if login url, show phones table only
def login(email, password):
    # Bypass if user is logged in
    # The property is_authenticated should return True if the user is authenticated, i.e. they have provided valid credentials. 
    # (Only authenticated users will fulfill the criteria of login_required).
    if current_user.is_authenticated:
        return True
    # Login evaluation
    # Once a user has authenticated, you log them in with the login_user function.
    if is_user(email, password):
        login_user(user_by_email(email))  # set flask login user
        return True
    else:
        return False


# Authorise new user requires user_name, email, password
def authorize(name, email, password):
    if is_user(email, password):
        return False
    else:
        auth_user = Users(
            name=name,
            email=email,
            password=password,
            phone="1234567890"
        )
        # encrypt their password and add it to the auth_user object
        auth_user.create()
        return True


# logout user
# User will be logged out, and any cookies for user's session will be cleaned up.
def logout():
    logout_user()  # remove flask login user

```

### TT3 Challenges/Hacks:  
Hack #1 Add Phone Number to Sign Up screen
Hack #2 Add logout to CRUD screen
Hack #3 Add login_required to another portion of project
 