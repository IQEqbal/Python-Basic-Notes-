## `tuple`

`_tuple = (val1, val2,..., valn)`

it is like a constant `list`
tuple is an `Iterable variable` and index based
we can not change it's size after declare ( `tuple` is immutable )
we can declare a `tuple` multiple times

```python
x = (1,2,3)  
print(x[0])
print(x)

x = (4,5)
print(x)
# x[0] = 6   TypeError
```

```
1
(1, 2, 3)
(4, 5)
```

##### difference between `(a,)` and `(a)`
```python
mylist = [100]
mytuple = (100)
my_tuple = (100,)

print(type(mylist))
print(type(mytuple))    # python think like it is (50 + 50)
print(type(my_tuple)
```

```
<class 'list'>
<class 'int'>
<class 'tuple'>
```
