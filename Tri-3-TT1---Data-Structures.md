## Python [Lists](https://docs.python.org/3/tutorial/datastructures.html#more-on-lists), [Dictionaries](https://docs.python.org/3/tutorial/datastructures.html#dictionaries), Iteration

Python Lists Vs Dictionaries (classes)  
List is a collection of index values pairs as that of array in JS.	
Dictionary is a hashed structure of key and value pairs.  

Space-Time Trade-Off  
It is more efficient to use a dictionary for lookup 
of elements because it takes less time to traverse in the dictionary than a list.
It takes more time for fetching a single element in a list than that of a dictionary because dictionary uses hash table for implementing the arrangement.
 
The list() Constructor:  
It is also possible to use the list() constructor when creating a new list.  
thislist = list(("Jake", "Jim", "Drew")) # note the double round-brackets  

Dictionaries:  
The values in dictionary items can be of any data type:
String, int, boolean, and list data types:

# LIST with dictionary records  
# Dictionary Records placed in a list
InfoDb = []

InfoDb.append({  
               "FirstName": "John",  
               "LastName": "Mortensen",  
               "DOB": "October 21",  
               "Residence": "San Diego",  
               "Email": "jmortensen@powayusd.com",  
               "cars":[a,b,c,d]  
              })  

thisdict = {  
  "brand": "Ford",  
  "electric": False,  
  "year": 1964,  
  "colors": ["red", "white", "blue"]  
}  
x = thisdict["brand"] # note the double square-brackets   
There is also a method called get() that will give you the same result:  
x = thisdict.get("model") # note the round-brackets  

How do we print white from the colors list  
print(thisdict["colors"][1])

## Iteration:  
