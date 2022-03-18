Python Classes/Objects
Python is an object oriented programming language.

Almost everything in Python is an object, with its properties and methods.

A Class is like an object constructor, or a "blueprint" for creating objects.

The __init__() Function
All classes have a function called __init__(), which is always executed when the class is being initiated.
Use the __init__() function to assign values to object properties, or other operations that are necessary to do when the object is being created.

Object Methods
Objects can also contain methods. Methods in objects are functions that belong to the object.

```

class Person:  
  def __init__(self, name, age):  
    self.name = name  
    self.age = age  

  def sayHello(self):   
    print("Hello my name is " + self.name)  

p1 = Person("Adam", 36)  
p1.sayHello()

```

