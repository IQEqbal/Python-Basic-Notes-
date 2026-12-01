`_str = "somthing"`

in python `str` is <u> immutable  </u>
`str` is <u> iterable</u> variable and index <u>based</u>
##### EX-1
```python
_str = "Python"
_str[0] = "J"
```

```
TypeError: 'str' object does not support item assignment
```
##### EX-2
```python
_str = "Python"
new_str = "j" + _str[1:]
```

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

