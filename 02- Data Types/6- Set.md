## `set`

`_set = {val1, val2, ... ,valn}`

it is like `dict` but it is index based 
and also it is `iterable variable` but we can't access to a specific index
we can access to it's indexes with using `for` loop and can `print`

we can't append an index into it, and we can't change an index of value
if we add a value that already exists in the `set`, the value doesn't add to it
**(A `set` does not allow duplicate value)**

> `set` and `dict` work based on Hash table

##### EX-1
```python
x = {1,2,3}
x[0] = 1
```

```
  File "c:\Users\Iqbal\Desktop\Coding\Python codes\app.py", line 2, in <module>
    x[0] = 1
    ~^^^
TypeError: 'set' object does not support item assignment
```

##### EX-2
```python
x = {1,2,3}

for i in x:
	print(i,end="")
```

```
123
```

##### EX-3
```python
x = {1,2,3,1}
print(x)
```

```
{1,2,3}
```
