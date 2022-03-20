
Object-oriented programming (OOP) is a programming paradigm that allows you to package together data states and functionality to modify those data states, while keeping the details hidden away. As a result, code with OOP design is flexible, modular, and abstract.

Python Classes/Objects  
Python is an object oriented programming language.  
Almost everything in Python is an object, with its  **attributes(properties) and methods(functions).**    
A Class is like an object constructor, or a "blueprint" for creating objects.  

###  __init__() Function - the Constructor
All classes have a function called __init__(), which is always executed when the class is being initiated.  Use the __init__() function to assign values to object properties.  

### Object Methods   
Objects can also contain methods. Methods in objects are functions that belong to the object.  

<img width="536" alt="image" src="https://user-images.githubusercontent.com/88572244/159127119-c96684d5-19de-4c63-87ce-3c8fde7ef6a2.png">



```

class Circle:
    # constructor
    def __init__(self, r, color):
        self.radius = r
        self.color = color

    def getRadius(self):
        return self.radius

    def getColor(self):
        return self.color

    def Area(self):
        return 3.14 * self.radius * self.radius
        # or  return 3.14 * self.Radius ** 2

# make a new green circle object of circle class of radius 10.
# You call the constructor by the name of the _class_, even though its name inside the class definition is __init__.
# Constructors do not return any value. A constructor is called one time per object, at the time it is created.
# when you call the constructor,  you are asking for an "instance" of the class which is an object  

newCircleObject = Circle(10, "Green")  

print( "Area of " + newCircleObject.getColor() + " circle is: ",  newCircleObject.Area())  

Area of Green circle is:  314.0

```


## Fibonacci Sequence using classes:

```
# fibonacci_class.py

class Fibonacci:
    def __init__(self):
        self.fiboSeq = [0,1]

    #__call__ is a special function in Python that, when implemented inside a class,
    # gives its instances (objects) the ability to behave like a function.
    # It means after implementing __call__ method inside the Python class,
    # we can invoke its instances like a function
    def __call__(self, n):
        if n < len(self.fiboSeq):
            return self.fiboSeq[n]
        else:
            # Compute the requested Fibonacci number
            fib_number = self(n - 1) + self(n - 2)
            self.fiboSeq.append(fib_number)  
        return self.fiboSeq[n]

# write a tester to run the program  
fibo_of = Fibonacci()  
print([fibo_of(i) for i in range(0,n)])  

```

## Challenges
1. Write Factorial function using classes, providing implementation of __call__.  
    * Print final number
    * Print sequence
2. Select your own Math function.  Write in Imperative and OOP form.
3. Write Palindrome function using classes, providing implementation of __call__.  
    * Evaluate if it is a palindrome
    * Evaluate complex algorithms eliminating spaces, case and special characters. "A man, a plan, a canal -- Panama!"
    * Use Test data, not input
    * Illustrate failure
4. Organize files, directories and menus for the first 3 weeks.  Use Teacher implementation as an example


