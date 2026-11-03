`_str = "somthing"`

in python `str` is <u> immutable  </u>
`str` is <u> iterable </u> variable and index <u>based</u>

## Combining variables in a string
### `string = f" {var1} {var2}"`

```python
a = "A"
b = "B"
c = f"{a} OK {b}"
print(c)
```

```
A OK B
```

---


## Special Characters 

special characters are predefined as string, and the system recognizes them 
از قبل تعریف شده هستن و به عنوان یک str هستن اما سیستم انها را میشناسد

### `\n`      (new line)
it takes the cursor to another line

### `\t`      (tab)
it make a tab (8 space or 4 space)

### `\r`    (return)
it takes the cursor to the first line
```python
print("Hello", "SS\rAA")
```

```
AAllo SS
```

---

## String Operators

### 1. ( `+` )
```python
print("AB" + "CD")
```

```
ABCD
```

### 2.  ( `*` ) 
```python
print("AB" * 3)
```

```
ABABAB
```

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

### `upper()`
it converts all the letters in a string to uppercase
```python 
print("eqbal".upper())
```

```
EQBAL
```

### `lower()`
turns all the letters to lowercase 
```python
print("EQBAL".lower())
```

```
eqbal
```

### `title()`
turns first letter of each word to uppercase
```python
_str = "cyber security is perfect"
print(_str.title())
```

```
Cyber Security Is Perfect
```


### `strip()`
removes the spaces from the beginning and end
```python
_str = "   cyber security is perfect    "
print(_str.strip())
```

```
cyber security is perfect
```

### `rstrip()`
Right strip 

### `lstrip()`
left strip 

### `find("a")`
gives us the index of a
if a is not exist in the string it turns -1
if instead of a we write several character it gives as the first index of characters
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

### `replace("a" , "b")`
replaces a and b in the string
