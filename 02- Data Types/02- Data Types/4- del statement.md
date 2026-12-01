### 1- usage of `del`
it is used to delete items from the existing collections 
> like: `list` `dect`


```python
x = [10,20,30,40]
del x[1]
print(x)
```

```
[10, 30, 40]
```


### 2-usage of `del`
`del` statement removes a variable name (reference) from the Namespace, not necessarily the object it self
> this method works for all variables 

```python
_list = [10,20,30,40]
_str = "Python"
_int = 20

del _list, _str, _int
```
> `[10,20,30,40]` is exist in RAM but `_list` doesn't refer to `[10,20,30,40]` anymore
> it mean `_lsit` is not exist in Namespace



### Another way to delete items from collections

```python
x = [10,20,30,40,50,60]
x[2:] = []
```


