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


## `range` function with `list`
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

## appending and changing item in `list`
### 1- slicing   
like `insert()`
``` python
x = [1,2,3,4]
x[2:4] = ["a","b"]

print(x)
```

```
[1, 2, 'a', 'b']
```

### 2- concatenation 
like `append()`
> teacher: don't use `+=` operator with list
##### i- `+=` 
```python
x = [1,2,3]
print(id(x))
x += [4]
print(id(x))
```

```
2501390677888
2501390677888
```
##### ii- `+` 
```python
x = [1,2,3]
print(id(x))
x = x + [4]
print(id(x))
```

```
1619778582400
1619780656448
```

### 3- Methods
`Obj.append(a)`
`Obj.insert(index, a)`



## `+` Concatenation `*` Repetition

### Concatenation 

`a = a + b`
> it is not concatenation `a += b`

##### EX-1
```python
print([1,2] + [3,4])   # [1,2,3,4]
```

##### EX-2
```python
lst = []
lst += "eqbal" 
print(lst)
```

```
['e', 'q', 'b', 'a', 'l']
```

##### EX-3
```python
lst = []
lst = lst + "eqbal" 
print(lst)
```

```
TypeError: can only concatenate list (not "str") to list
```


### Repetition
```python
print([0] * 4)
print([1,2] * 4)
```

```
[0, 0, 0, 0]
[1, 2, 1, 2, 1, 2, 1, 2]
```

