## Hashing Passwords With Werkzeug

Any time you want to login to a website/app, you need a password. It's very important not to store passwords as-is in a database; you need to do something called hashing which converts the password into a hash which is a big long string of text and characters.

Hashing is a one-way function to scramble data — it takes readable text and transforms it into a completely different string of characters with a set length. However, unlike other encryption algorithms that transform data, hashing is nearly impossible to revert. So if hackers get a hold of a database with hashed passwords, hash decoding is a futile task.  

### werkzeug.security methods generate_password_hash to create a hashed password and, check_password_hash to check the hashed password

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
