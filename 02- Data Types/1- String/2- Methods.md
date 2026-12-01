## Methods of string

in python `str` is immutable
it mean when we reassign or use methods, the name of string refers a new object not pervious object 
```python
name = "Eqbal"
name = "Ahmad"
name.upper()
```

```
IN RAM
               Eqbal
               Ahmad
name --------> AHMAD
```

>In python everything is an object and each object has its own special functions that those functions called Methods  



| Method  | Parameters    | Output | Description                                                                                                  |
| ------- | ------------- | ------ | ------------------------------------------------------------------------------------------------------------ |
| upper   | none          | --     | Returns a string in all uppercase                                                                            |
| lower   | none          | --     | Returns a string in all lowercase                                                                            |
| title   | none          | --     | turns first letter of each word to uppercase                                                                 |
| strip   | none          | --     | Returns a string with the leading and trailing whitespace removed                                            |
| rstrip  | none          | --     | right strip                                                                                                  |
| lstrip  | none          | --     | left strip                                                                                                   |
| find    | item          | index  | Returns the index of item                                                                                    |
| index   | item          | index  | Returns the leftmost index where the substring item is found and causes a runtime error if item is not found |
| replace | old, new      | --     | Replaces all occurrences of old substring with new                                                           |
| split   | separator     | --     | turns first letter of each word to uppercase                                                                 |
| join    | list          | --     | turns a str to a list  `separator.join(list)`                                                                |
| count   | item          | number | Returns the number of occurrences of item                                                                    |
| format  | substitutions | --     | Works like format specifiers in C language                                                                   |


### 1- `upper()`
it converts all the letters in a string to uppercase
```python 
print("eqbal".upper())
```

```
EQBAL
```

### 2- `lower()`
turns all the letters to lowercase 
```python
print("EQBAL".lower())
```

```
eqbal
```

### 3- `title()`
turns first letter of each word to uppercase
```python
_str = "cyber security is perfect"
print(_str.title())
```

```
Cyber Security Is Perfect
```


### 4- `strip()`
removes the spaces from the beginning and end
```python
_str = "   cyber security is perfect    "
print(_str.strip())
```

```
cyber security is perfect
```

### 5- `rstrip()`
Right strip 

### 6- `lstrip()`
left strip 

### 7- `find("a")`
gives us the index of `a`
if `a` is not exist in the string it turns -1
if instead of `a` we write several character it gives as the first index of characters
```python
print("Eqbal".find("b"))
print("Eqbal".find("x"))
print("Eqbal".find("bal"))
print("Eqbal".find("byx"))
```

```
2
-1
2
-1
```

### 8- `index("a")`
gives us the index of `a`
if `a` is not exist in the string it turns an `ValueError`
if instead of `a` we write several character it gives as the first index of characters
```python
print("Eqbal".find("w"))
```

```
ValueError: substring not found
```


### 9- `replace("a" , "b")`
replaces a and b in the `str`

### 10- `split("separator")`
it turns a `string` to a `list`
it's default value is a whitespace  `" "`

```python
_str = "I love Python programming"
_list = _str.split()
print(_list)
```

```
['I', 'love', 'Python', 'programming']
```

### 11- `"separator".join(list)`
`join` turns a `str` to a `list`

```python
_lsit = ['I', 'love', 'Python', 'programming']
_str = " ".join(_list)
print(_str)
```

```
I love Python programming
```

### 12- `format(value)`
this method is based on Format Specifiers in C language
it mean work like that 
##### EX-1
```python
name = "Eqbal"
age = 21
score = 98.34542         # even it rounds off
print("name :{} , age : {} , score : {:.2f}".format(name, age, score))
```

```
name :Eqbal , age : 21 , score : 98.35
```

