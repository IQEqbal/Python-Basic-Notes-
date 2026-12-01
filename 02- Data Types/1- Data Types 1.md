## Variable 

it has many type
* `int` (integer) 
* `float` 
* `bool` (boolean)
* `str` (string) 
*  ......

```python
_int = 4
_float = 3.4
_bool = True
_str = "Eqbal"

print(type(_int))
print(type(_float))
print(type(_bool))
print(type(_str))
```

```
<class 'int'>
<class 'float'>
<class 'bool'>
<class 'str'>
```

### Rules for naming variable

| True  | false |
| ----- | ----- |
| ab=5  | aB=5  |
| AB=5  | Ab=5  |
| ab2=5 | 2ab=5 |


---
### Iterable Variable
an object that contains a collection of elements that can be accessed one by one, allowing is to iterate over them using a *loop*
or 
they consist of a collection of elements that can be accessed sequentially, meaning we can also iterate over them in a loop 
like : *str, list, tuple, dict, set, ...*

```python
_str = "Eqbal"
for x in _str :
    print(x, end =" ")
```

```
E q b a l
```

### Iterator variable
it is a variable that moves through the elements of an iterable

```python
language = "Pyhton"
for i in language:
    line 1
    line 2
```

> `i` is a iterator 