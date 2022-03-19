
Object-oriented programming (OOP) is a programming paradigm that allows you to package together data states and functionality to modify those data states, while keeping the details hidden away. As a result, code with OOP design is flexible, modular, and abstract.

Python Classes/Objects  
Python is an object oriented programming language.  
Almost everything in Python is an object, with its properties and methods.  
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
        self.fiboseq = [0, 1]

    #__call__ is a special function in Python that, when implemented inside a class,
    # gives its instances (objects) the ability to behave like a function.
    # It means after implementing __call__ method inside the Python class,
    # we can invoke its instances like a function
    def __call__(self, n):
        # Validate the value of n
        #The isinstance() function in Python returns true or false if a variable matches a
        # specified data type. isinstance(variable_to_check, data_type)
        if not (isinstance(n, int) and n >= 0):
                raise ValueError
        if n < len(self.fiboseq):
            return self.fiboseq[n]
        else:
            # Compute and cache the requested Fibonacci number
            fib_number = self(n - 1) + self(n - 2)
            self.fiboseq.append(fib_number)
            return self.fiboseq[n]
```




## Class Menu
```
"""
questy.py - class style questions
"""

class Prompt:
    def __init__(self, prompt, action):
        self.Db = []
        self.prompt = prompt
        self.action = action

class Prompts:
    #Initializes dictionaries
    def __init__(self, options):
        #Parameter options is a list with format:
        #[0] - Prompt
        #[1] - Command

        self.exit = "Exit"
        self.banner = None
        self.singlepass = True
        self.lastchoice = None

        #Dictionaries for Prompts class
        self.options = {}   #question option
        self.commands = {}  #command line options

        #Exit for Prompts
        self.options[0] = Prompt(self.exit, None)
        #Exit for commands
        self.commands[self.exit.lower()] = None

        #Loop options to build Dictionaries
        for op in options:
            index = len(self.options)
            self.options[index] = Prompt(op[0], op[1])
            self.commands[op[0].lower()] = op[1]

    #setter for single or multiple pass
    def set_recurse(self, recurse):
        self.singlepass = not recurse

    #setter for banner
    def set_banner(self, banner):
        self.banner = banner

    #getter for user choice
    def get_choice(self):
        return self.lastchoice

    #question prompts
    def print_prompts(self):
        print()
        if self.banner != None:
            #alternate heading
            print(self.banner)

        #question prompts
        for key, value in self.options.items():
            print(key, '->', value.prompt)

    #menu selection and execute
    def choice(self):
        # get choice from user
        choice = input("Type your choice> ")
        # validate choice and run
        #execute selection
        try: #try converting to integer
            #convert to number
            choice = int(choice)
            if choice == 0: #exit choice, stop loop
                return True  #stop
            try:  #try as function function
                self.lastchoice = choice
                prompt = self.options[choice]
                action = prompt.action
                action()
            except:
                try:  #try as playground style
                    exec(open(action).read())
                except:
                    print(f"Bad action: {action}")
                #end function try
            #end playground try
        except ValueError: #not a number error
            print(f"Not a number: {choice}")
        except: #traps all other errors
            print(f"Invalid choice: {choice}")
        #end validation try
        return False or self.singlepass

    #command prompt and execute
    def command(self):
        #True keeps help command in loop
        while True:
            #banner
            print()
            if self.banner != None:
                print(self.banner)
            #selection
            choice = input("Type a command (h for help)> ")
            #help prints commands
            if choice == "h":
                for command in self.commands:
                    print(command)
            #exit leaves command shell
            elif choice == self.exit.lower():
                return True
            #all others try executions
            else:
                try:  # protects/traps errors from user
                    self.lastchoice = choice
                    action = self.commands[choice]
                    action()
                except:
                    try:
                        exec(open(action).read())
                    except:
                        print(f"Not a command: {choice}")
                    #end open try
                #end command try
                return False or self.singlepass
        #end while loop

    # question style
    def question(self):
        self.print_prompts()    #question options
        stop = self.choice()    #user action
        if stop:                #stop
            return
        self.question()         #continue via recursion

    #traditional menu style
    def menu(self):
        self.question()

    #shell based style
    def shell(self):
        stop = self.command()   #commnad prompt
        if stop:                #stop
            return
        self.shell()            #continue via recursion

class Question(Prompts):
    #Initializes dictionaries
    def __init__(self, banner, options):
        Prompts.__init__(self, options)
        self.set_recurse(False)
        self.set_banner(banner)

class Menu(Prompts):
    #Initializes dictionaries
    def __init__(self, banner, options):
        Prompts.__init__(self, options)
        self.set_recurse(True)
        self.set_banner(banner)
```  

Object-oriented programming is ultimately about taking a huge problem and breaking it down to solvable chunks. For each mini-problem, you write a class that does what you require. And then — best of all — you can reuse those classes, which makes it even quicker to solve the next problem.  

## Challenges:
1. Make a student class and print name and grade
2. Make your own menu using classes.
3. (Quiz)
