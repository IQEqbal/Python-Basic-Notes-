| Method  | Parameters     | Output    | Result     | Description                                      |
| ------- | -------------- | --------- | ---------- | ------------------------------------------------ |
| append  | item           | --        | mutator    | Adds a new item to the end of a list             |
| insert  | position, item | --        | mutator    | Inserts a new item at the position given         |
| remove  | item           | --        | mutator    | Removes the first occurrence of item             |
| index   | item           | index     | return idx | Returns the position of first occurrence of item |
| count   | item           | number    | return ct  | Returns the number of occurrences of item        |
| reverse | none           | --        | mutator    | Modifies a list to be in reverse order           |
| sort    | none           | --        | mutator    | Modifies a list to be sorted                     |
| pop     | none           | last item | hybrid     | Removes and returns the last item                |
| pop     | position       | item      | hybrid     | Removes and returns the item at position         |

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

### 5- count()      `obj.count(val)`

it counts how many `val` is in the `list` or `string`

```python
message = "welcome to programming"
lst = [1,2,31,1,4,1,5]
print(message.count("e"), lst.count(1))
```

```
2 3
```


### 6- reverse()      `obj.reverse()`

```python
x = [1,2,3,4]
x.reverse()
print(x)
```

```
[4, 3, 2, 1]
```

### 7- sort              `obj.sort()`

```python
x = [4,2,1,5]
x.sort()
print(x)
```

```
[1, 2, 4, 5]
```

### 8- pop()              `var = obj.pop()`

```python
x = [4,2,1,5]
y = x.pop()
print(x)
print(y)
```