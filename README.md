# ECE-2112-PA-1
**Made by: Adrian Earl A. Ng | 2ECE-C** \
\
This repository contains Programming Assignment 1 for the course "ADVANCED COMPUTER PROGRAMMING AND ALGORITHMS" with code ECE2112 during S.Y.2026-2027.
Programming Assignment 1 has 3 python problems related to Module 1: Base Computing with Python.
# A. Word Rotation Problem
Create a function named `rotate_word()` that accepts a non-empty string. Move the first character of the string to the end while keeping all remaining characters in their original order. Preserve the capitalization of every character. 

The function named `rotate_word()` was created using indexing and slicing. Examples "python", "logic", "Code", and "A" were used to demonstrate the output of custom function `rotate_word()`. The inbuilt function `print ()` was used to allow multiple outputs in one cell. An extra example was included using the phrase "Super Califragalisticexpialidocious". 
```python
def rotate_word(word):
    return word[1::1] + word[0]

print (rotate_word("python"))
print (rotate_word("logic"))
print (rotate_word("Code"))
print (rotate_word("A"))
print (rotate_word("Super Califragilisticexpialidocious"))
```

# B. Username Builder Problem
Create a function named `make_username()` that accepts two strings: `first_name` and `last_name`. The function must: 
1. convert all letters to lowercase;
2. remove all spaces from the first name; 
3. remove all spaces from the last name; and 
4. join the processed first and last names using one period (.). 

The function named `make_username` was created using the operations `.lower()` and `.replace()` to make every letter in the name lowercase and delete all spaces respectively. Variables f and l were used to hold the string values of `first_name` and `last_name` for modification. Examples "Ada Lovelace", "Alan Turing", and "Ana Maria De Leon" were used to demonstrate the output of custom function `make_username()`. The inbuilt function `print ()` was used to allow multiple outputs in one cell.
```python
def make_username(first_name, last_name):
    f = first_name.lower().replace(" ", "")
    l = last_name.lower().replace(" ", "")
    return f + "." + l

print (make_username("Ada", "Lovelace"))
print (make_username("Alan", "Turing"))
print (make_username("Ana Maria", "De Leon"))
```

# C. Bookend Swap Problem
Create a function named `swap_bookends()` that accepts a list containing at least two elements. Unpack the list into three variables: `first` – the first element; `middle` – a list containing everything between the first and last elements; and `last` – the last element.

The function named `swap_bookends()` was created using lists and extended iterable unpacking. The function takes the first and last entries in `items` and assigns them to `first` and `last`. All other entries are assigned to `*middle`. "*" was added to middle to serve as a catch all for all entries not in the first or last position. Examples "[1, 2, 3, 4, 5, 6]", "['red', 'green', 'blue']", and "[8, 3]" were used to demonstrate the output of custom function `swap_bookends()`. The inbuilt function `print ()` was used to allow multiple outputs in one cell.
```python
def swap_bookends(items): 
    first, *middle, last = items
    return last, *middle, first

print(swap_bookends([1, 2, 3, 4, 5, 6]))
print(swap_bookends(["red", "green", "blue"]))
print(swap_bookends([8, 3]))
```

**README File Version History:** \
August 26, 2026 - Initial README output
August 27, 2027 - Details for each solution was added
