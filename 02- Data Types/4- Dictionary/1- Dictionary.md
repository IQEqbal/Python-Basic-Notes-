## `dict`

`_dict = {A:a, B:b,..., N:n}`
> N: key
> n: value

dictionary is an `iterable varibale` and key based
if several value have a same kay 

```python
x = {"A":5, "B":10, "C":15, "A":3}

print(x)
print(x["A"])

# to print keys
for i in x:
    print(i)

# to print values
for i in x:
    print(x[i])
```

```
{'A': 3, 'B': 10, 'C': 15}
3
A
B
C
3
10
15
```

### to append in `dict`
```python
x = {"A":5, "B":10, "C":15}
x["D"] = 20
```

### `del` statement 
to delete value from a `dict`
```python
x = {"A":5, "B":10, "C":15}
del x["B"]
print(x)
```

```
{'A': 5, 'C': 15}
```
