# 
## Hashing Passwords With Werkzeug

Any time you want to login to a website/app, you need a password. It's very important not to store passwords as-is in a database, instead you need to do something called hashing which converts the password into a hash which is a big long string of text and characters.

Hashing is a one-way function to scramble data — it takes readable text and transforms it into a completely different string of characters with a set length. However, unlike other encryption algorithms that transform data, hashing is nearly impossible to revert. So if hackers get a hold of a database with hashed passwords, hash decoding is a futile task.  

### Werkzeug is a comprehensive WSGI web application library. It is a WSGI toolkit that implements requests, response objects, and utility functions. This enables a web frame to be built on it. The Flask framework uses Werkzeg as one of its bases.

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

from flask_login import UserMixin, LoginManager
# from flask_login import current_user, login_user, logout_user
from __init__ import app, db


# The most important part of an application that uses Flask-Login is the LoginManager class. You should create one for your application like this:  

login_manager = LoginManager()

# The login manager contains the code that lets your application and Flask-Login work together, such as how to load a user from an ID,  
where to send users when they need to log in, and the like.  
Once the actual application object has been created, you can configure it for login with:

login_manager.init_app(app)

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
    if current_user.is_authenticated:
        return True
    # Login evaluation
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
def logout():
    logout_user()  # remove flask login user

```