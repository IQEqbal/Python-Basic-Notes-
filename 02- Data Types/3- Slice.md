it is specific to index based and iterable variables
like: `str`, `list`, `tuple`
`[start:end:step]`


```python
x = [1,2,3,4,5,6,7,8,9,10]

x[:4]       # [1,2,3,4]
x[4:]       # [5,6,7,8,9,10]
x[:]        # [1,2,3,4,5,6,7,8,9,10]
x[::2]      # [1,3,5,7,9]
```

when we give `step` a negative value, it starts from the end of the sequence

```python
x = [1,2,3,4,5,6,7,8,9,10]

x[::-1]       # [10,9,8,7,6,5,4,3,2,1]
x[::-3]       # [10,7,4,1]
x[::-40]      # [10]
x[:4:50]      # [1]
```


`[start:end:step]`
> in python when slicing `start` is included but `end` is not included

```python
x = "Eqbal"
print(x[0:4])
```

```
Eqba
```