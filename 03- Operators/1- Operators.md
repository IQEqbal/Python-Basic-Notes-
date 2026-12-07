### Arithmetic operators

| operators | name                   |
| --------- | ---------------------- |
| +         | addition               |
| -         | subtaction             |
| *         | multiplication         |
| **        | exponentiation (power) |
| /         | division               |
| //        | integer division       |
| %         | modulo                 |
### Comparison operator

| operators | name                  |
| --------- | --------------------- |
| ==        | equal                 |
| !=        | not equal             |
| >         | greater then          |
| <         | less then             |
| >=        | greater then or equal |
| <=        | less then or equal    |

### Logical operators

| operators |                                                               |
| --------- | ------------------------------------------------------------- |
| and       | first check left side if it is false doesn't check right side |
| or        |                                                               |
| not       |                                                               |
##### EX-1
```python
yesno = input('Enter Yes or No:')
if yesno[0] == 'Y' and len(yesno) > 0:
   print('Yes!')
```
> if user just insert `enter`
```
  File "c:\Users\Iqbal\Desktop\Coding\Python codes\app.py", line 2, in <module>
    if yesno[0] == 'Y' and len(yesno) > 0:
       ~~~~~^^^
IndexError: string index out of range
```

##### EX-2
```python
yesno = input('Enter Yes or No:')
if len(yesno) > 0 and yesno[0] == 'Y':
   print('Yes!')
```
> if user just insert `enter` doesn't raise any error



### identity operators
it is used to check whether two variables refer to the same object 

| operator | usage                            |
| -------- | -------------------------------- |
| is       | do tow thing refer to one object |
| is not   |                                  |
##### EX-1
```python
a = [1,2,3]
b = a
c = [1,2,3]

print(a==b)
print(a==c)
 
print(a is b)
print(a is c)
```

```
True
True
True
False
```

##### EX-2
```python
x = "ABC"
y = "ABC"
print(x is y)
```

```
True
```

### Membership operator

| operator | usage                                 |
| -------- | ------------------------------------- |
| in       | checks that the value in the variable |
| not in   |                                       |
```python
a = [1,2,3]

print(2 in a)
print(4 in a)
print(4 not in a)
```

```
True
False
True
```


```python
b = ['q', 'u', 'i']
z = b
b[1] = 'i'
z.remove('i')
print(z)
```


### Ternary Operator

```python
result = x if condition else y
```

```python
age = 20
status = "Adult" if age => 18 else "Minor"
```


