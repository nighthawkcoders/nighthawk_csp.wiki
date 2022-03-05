TT0 Python Menu, Replit, GitHub

## Python Menu 
 
```
"""
Introduction to Console Programming
Writing a function to print a menu
"""


# Menu options in print statement
def print_menu1():
    print('1 -- Stringy' )
    print('2 -- Numby' )
    print('3 -- Listy' )
    print('4 -- Exit' )
    runOptions()


# Menu options as a dictionary
menu_options = {
    1: 'Stringy',
    2: 'Numby',
    3: 'Listy',
    4: 'Exit',
}

# Print menu options from dictionary key/value pair
def print_menu2():
    for key in menu_options.keys():
        print(key, '--', menu_options[key] )
    runOptions()

# menu option 1
def stringy():
    print('You chose \' 1 -  Stringy\'')

# menu option 2
def numby():
    print('You chose \' 2 - Numby\'')

# menu option 3
def listy():
    print('You chose \'3 - Listy\'')


# call functions based on input choice
def runOptions():
    # infinite loop to accept/process user menu choice
    while True:
        try:
            option = int(input('Enter your choice 1-4: '))
            if option == 1:
                stringy()
            elif option == 2:
                numby()
            elif option == 3:
                listy()
            # Exit menu    
            elif option == 4:  
                print('Exiting! Thank you! Good Bye...')
                exit() # exit out of the (infinite) while loop
            else:
                print('Invalid option. Please enter a number between 1 and 4.')
        except ValueError:
            print('Invalid input. Please enter an integer input.')

if __name__=='__main__':
    # print_menu1()
    print_menu2()
```

### Exception Handling - Python Try-Except-Finally
When an error occurs, or exception as we call it, Python will normally stop and generate an error message.
These exceptions can be handled using the try statement:
![Exceptions](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/assets/Py-try-finally.jpg)


**Note: All your code should be on replit for easy view. You must have version control connected and have history showing individual work. This is MANDATORY.  
![Replit](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/assets/Replit-GitHubRepo.jpg)

### Learning Considerations  
Many of the following concepts should be in your final Create Task    
  
You will need to checkout on Python on several concepts like  
 * A. Variable assignments
 * B. Loops and zero based counting  * Note: Loopy (Imperative Programming Style)    
 * C. Dictionaries, Lists, Two-dimensional (2D) lists(arrays)

You can substitute checkouts, if you follow guidelines with your own ORIGINAL code, we will need to verify ORIGINALITY    
Project Focus: Animated Monkey Jumpers - Build a class diagram on a monkey as an object versus two-dimensional array  

##  
### Moving these concepts into MVC is considered 'A' work by Mr. Mortensen.  Such students will be amazing candidates for CSA.   

