### Organization and Cleaning
As development continues, we need to consider cleaning up our repository, runtime, and deployment on Replit.  Here are considerations required before turning in your next assignment.
1. Time box method in README for looking at week-over-week accomplishments is a standard.  README can cover time box and purpose.
    * Week 0 Menu, Tree, Matrix, Swap
    * Week 1 Car List, Fibonacci
    * Week 2 Fibonacci Class, Math Class, Adventure File
2. Directory structure for finding code.  Since these are short subjects, you could organize by when you implemented them or it would be equally fine to organize by subject.
```
src\
   week0\
   week1\
   week2\
```
3. Organizing your menu.  Often how you present things does not match your internal organization.  Our learning may not match how we think about the elements.
```
=========================
Main Menu
=========================
0 -> Exit
1 -> Data
2 -> Math
3 -> Adventure
Type your choice> 
```

Note: Data and Math should be familiar.  Adventure has been added to show that a menu could be used in different fashion, as a Menu is simply a question (title) and a response (options).

### OOP Introduction   

Object-oriented programming (OOP) is a programming paradigm that allows you to package together data states and functionality to modify those data states, while keeping the details hidden away. As a result, code with OOP design is flexible, modular, and abstract.

Python Classes/Objects  
Python is an object oriented programming language.  
Almost everything in Python is an object, with its  **attributes(properties) and methods(functions).**    
A Class is like an object constructor, or a "blueprint" for creating objects.  

###  __init__() Function - the Constructor
All classes have a function called __init__(), which is always executed when the class is being initiated.  Define an __init__() function to assign values to object properties.
```python
class Fibonacci:
    def __init__(self):
        self.fiboSeq = [0, 1]
```

### __call__() Function 
The __call__ function/method is a special to Python, when implemented inside a class, this gives its instance (or object) the ability to behave like a function. 

Definition of __call__.  The __call__ method  is defined inside the Python class.  The method allows the object instance to invoke this method using a function like notation. Here is the Fibonacci example method:

```python
    def __call__(self, n):
        if n < len(self.fiboSeq):
            return self.fiboSeq[n]
        else:
            # Compute the requested Fibonacci number
            fib_number = self(n - 1) + self(n - 2)
            self.fiboSeq.append(fib_number)
        return self.fiboSeq[n]
``` 

Usage. Step one is to make an object/instance of the class Fibonacci, fibo_of is that object.  The second step is to use "fibo_of" like a function and passing it the parameter 5.  This will perform the __call__ method and since it run inside the print it's return value will be output: 3.  This is from the fibonacci sequence (0,1,1,2,3).
```python
fibo_of = Fibonacci()
print(fibo_of(5))
```

    

### Object Methods   
Objects can have a lot more data and contain many methods. Methods in objects are functions that belong to the object.  Illustrated are some examples.  

<img width="278" alt="image" src="https://user-images.githubusercontent.com/88572244/159189174-53bffd9c-78c4-41d3-90b8-225616c82085.png">


```


```


```


```

## Challenges
1. Organize files, directories and menus for the first 3 weeks.  Use Teacher implementation as an example.  Make sure that work is organized so it is easy to illustrate this weeks assignments.
2. Write Factorial function using classes, providing implementation of __call__.  
    * Print final number
    * Print sequence
3. Select your own Math function.  Write it in Imperative and OOP form.  Some Math functions have been provided.  Think about inputs and outputs to present to Teacher.  It is preferred to have Test data, not input to illustrate code.
4. Write Palindrome function using classes, providing implementation of __call__.  
    * Evaluate if it is a palindrome
    * Evaluate complex algorithms eliminating spaces, case and special characters. "A man, a plan, a canal -- Panama!"
    * Use Test data, not input
    * Illustrate failure


