To follow along, you can open up the Python interpreter by running `python` in your command prompt. This will allow you to run Python line-by-line in your console.
###### Comments
Before we begin, it is worth noting that "#"s are used to indicate single line comments in Python. Comments are pieces of text not run as code. They are purely there for humans to see. Anything in a line following a "#" will be disregarded by Python. For multiline comments, wrap the text in triple double-quotes.
```
#This is a single line comment
some code #This is a single line comment
"""
This is a multiline comment.
This is a multiline comment.
This is a multiline comment.
This is a multiline comment.
"""
```
### Types
Data can be saved in several forms in programming languages. These forms are called types.
Each programming language has its own set of types and methods for handling those types. We will be going over Python's **native** types.

By **native** types, I mean types that are built-in to Python. 
These come in a couple of categories:
- Numerics
- Sequences
- Mappings
- Files
- Classes
- Instances
- Exceptions

For the time being, we will largely be working with the first four. 
It is worth noting that values in Python are **dynamically** typed, as opposed to statically typed. 
This means values do not have to be instantiated or declared with a specific type. Python will *dynamically* determine the type.

##### Numerics
Numeric types are ones you should already be familiar with if you know basic mathematics.
These types hold numeric values in Python.

- int - your generic integer of a limited size (32 or 64 bit depending on your platform (which means 2^31, 2^63))
- long - reserved for very large integers (larger than the normal int)
- float - floating point numbers (numbers with decimal values)
- complex - you know, complex. our numbers with imaginary parts.

##### Sequences
Sequences are data types that are sequences of *any* type. For example, a few simple ones are `list` and `set`.
A `list` is a sequence of other data types that you can add to, remove from, etc. A `set` is simply a `list` of unique values and has additional functionality of set mathematics (union, difference, etc).
```
>> [1,2,3,4,5] # is a list
[1,2,3,4,5]
>> list() # creates an empty list
[]
>> [] # creates an empty list
[]
>> {1,2,3,4,5} # is a set
set([1,2,3,4,5])
>> set() # creates an empty set
set([])
>> {} # creates an empty DICT! (not a set, be careful - we'll talk about dicts later.)
```
A `tuple` is a unchangeable `list` of a size determined at declaration. We call this an **immutable** datatype. 
Mutability is determined by whether or not Python can naturally change the value of this data type **in place**, which means without defining a new variable at a different memory location.
Types like numerics and tuples are data types whose value cannot be altered without completely reconstructing the value at a different location. So, `list` can be altered by changing values at specific indices or by adding or removing elements, a `tuple` cannot.
```
>> (1,2,3,4,5) # is a tuple
(1, 2, 3, 4, 5)
>> () # creates an empty tuple
()
>> tuple() # creates an empty tuple
()
```
A common question at this point is **why would anyone use tuples**. Well, for one, tuples take up less space than lists and are more efficient than lists in cases where you only need a set of values that do not change (like RGB values, coordinates, etc). If you're wondering why this is the case, feel free to ask.

Another very important sequence type is `str`, which stands for string. A string is a sequence of characters visually represented as one entity. They are usually values wrapped in single or double quotes.
```
>> "this is a string"
"this is a string"
>> "this is also a string 1234560--@*(#&$^(@()))"
"this is also a string 1234560--@*(#&$^(@()))"
>> "123456" # still a string, not an int because of the quotes!
"123456"
>> len("this is a string") #sequences have a length! so running `len` (built in) will give you its length
16
```

Those are the sequences you will probably be working with for now. There are more (not many more) that you can learn about here: https://docs.python.org/2/library/stdtypes.html.

##### Mappings
Remember how we mentioned `dicts` before? Mappings are basically just dicts - short for dictionary. As the word suggests, a Python dictionary is a simple mapping: key-value pair. A dictionary can help you look up a `value` for a corresponding `key`.
```
>> dict() # creates an empty dict
{}
>> {} # remember? creates an empty dict
{}
>> {"chris": "lee"} # "chris" -> "lee" key-value pair
{"chris": "lee"}
>> {"1": 5, 5: "chris"} # very flexible with its types
{"1": 5, 5: "chris"}
```
The values of dictionaries can be of any Python type, even other dictionaries! Keys, however, are more particular because of how a dictionary works. 

Python dictionaries are extremely fast at looking up values! If you think about it, the way to look up values, say in a `list`, would be to go through one by one until you find the right value.

Dictionaries can do this in 1 operation! It does this by **hashing**. Hashing is the process of using a hashing function to convert a `key` to a `hash` (some numeric value resulting from a hashing function). 
Now, the dictionary can just use this number as an index in a list. To look up a specific key-value pair, it will simply re-hash the key the same way and look up that index in the list.
As a result, dictionary `keys` much be values that are hashable. Usually, these are values that Python can generate a hash for consistently - meaning, types that are **immutable**. `lists` for example, cannot be hashed because they can contain any number of elements of any value at any time.

##### File Objects
File objects allow you to interact with files on your system.
You use the built-in python function `open` to gain access to a file.
You can't have multiple people writing to a file at the same time (conflicts and such. you can't write the same memory location at the same time), so it is important to deal with opening files in a very specific and safe way.
We open files for reading or writing in a **context manager**. Essentially, Python allows you to create objects for only a certain context. Once Python exits that context, those objects are released and destroyed, allowing others to write to the file.
```
"""
The 'rb' means read-binary.
The alternative is usually 'wb' for write-binary. This will create a file if it does not exist, or remove the contents of the existing file.
You can also do 'ab' append-binary (adding to a file) This will not erased existing content.
"""
with open("somefile.txt", 'rb') as f: # set the open File object as f
  print f.read() # read everything and print it
```

### Variables
Now that you know about the types of data, you can assign them to Variables to save them and use for later in the program. You do this by using the "=" operator. This allows you to set values to variables. Variables must start with a letter and can contain 0-9, a-Z,`-`, and `_`.
In programming, naming variables is extremely important. There are certain etiquettes you are expected to follow.

For one, you must name them something that makes sense. For example, if you want to save the number of bunny rabbits:
```
# These are all okay
bunnies = 5
rabbits = 5
bunny_rabbits = 5
number_of_bunnys = 5
# THIS IS NOT OKAY
x = 5
br = 5
SHIT = 5
```
For variable names that can be divided into words, like `bunny_rabbits`, it is standard to use the `_`.

Check out the following examples to learn about some things you can do.
(The values will not actually show up unless you enter just the variable again.)
```
>> bunnies = 2
2
>> bunnies = bunnies + 1 # mommy & daddy had a baby rabbit.
3
>> bunnies += 1 # mommy & daddy had another baby rabbit
4
>> bunnies *= 2 # omg they doubled!
8
>> bunnies **= 2 # omg its exponential!
64
>> bunnies /= 5 # oh noes, foxes came.
12
```
WAIT A SECOND. 64/5 = 12?
This is what we call **int division**. When Python divides 2 `int`s, it will return another `int`, by chopping off the decimals. To get a `float`, you must perform the division with at least 1 float.
```
>> bunnies /= 5.
2.4
>> carrots = 10
10
>> carrots / bunnies #how many carrots for each bunny? 
4.1666666667
```

### Homework
For homework, keep playing with all the other datatypes. Figure out what mathematical operations you can perform on them, or what other functionalities they have.
Be able to:
 - `str` - copy a word `n` times, shift all the characters by 1 in the alphabet, get substrings
 - `list` - add new elements, remove elements, change element values, find index of specific elements, combine lists
 - `set` - add new elements, remove elements, union/difference of sets
 - `tuple` - try to change values, add values, etc.
 - `dict` - create a dictionary, add new key-value pairs, look up values, get a list of keys, get a list of values, sort the dictionary by keys, sort the dictionary by values

It's not important to get through all of them, but eventually these are all skills you will need to learn. Learn by experimentation. Learn by trial-error. Learn by google :). Feel free to ask when you have questions.
Research on your own about **type casting** in Python.