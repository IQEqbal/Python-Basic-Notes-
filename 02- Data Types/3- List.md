# `_list = [a,b,c, ... ,n] `

`list` is an iterable variable that stores multiple item in sequence
each item has an index

to access or modify (change) each item, we cam use square brackets [ ]

```python
_list = [1,2,3,"eqbal",5]

print(_list[1])

print(_list)
_list[0] = "cyber"  
print(_list)
```

```
2
[1, 2, 3, 'eqbal', 5]
['cyber', 2, 3, 'eqbal', 5]
```


## range function with list
### `list(range(a, n, b))`
a : star
n : stop
b : step
```python
print(list(range(10)))            # [0,1,2,3,4,5,6,7,8,9]
print(list(range(0,10)))          # [0,1,2,3,4,5,6,7,8,9]
print(list(range(10,0,-1)))       # [10,9,8,7,6,5,4,3,2,1]
print(list(range(0,10,2)))        # [0,2,4,6,8]
```

### appending and changing item in `list`
#### 1- slicing 
``` python
x = [1,2,3,4]
x += [5]
x[2:4] = ["a","b"]

print(x)
```

```
[1, 2, 'a', 'b', 5]
```

#### 2- Methods
`Obj.append(a)`
`Obj.insert(index,a)`

## Methods of List

### 1 - append()             `Obj.append(a)`
to add a value to end of a list
that value adds in the son of list

```python
_list = [1,3,4,5]
_list.append(6)
# [1,3,4,5,6]
```

### 2- insert( , )             `Obj,insert(index,a)`
to insert a value at a specific index 
(to add a value in to a desire index)

```python
_list = [1,3,4,5]
_list.(1,"Eqbal")
# [1,"Eqbal",4,5]
```

### 3- remove()         `Obj.remove(a)`
to remove a value from a list
if a value appears multiple times, it removes the first occurrence of that value
اگر از ان مقدار زیاد بود نزدیکتزن اندکس را حذف میکند نه تمام انرا

```python
_list = [1,2,2,2]
_list.remove(2)
# [1,2,2]
```

### 4- index()           `Obj.index(a)`
it returns the index of  the value that we inserted

```python
_list = [1,2,3,4]
print(_list.index(3))
```

```
2
```
