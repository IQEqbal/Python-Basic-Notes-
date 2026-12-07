OOP is a programming paradigm that organizes software around object, which combine fata and behavior
### Programing paradigm 

#### i- Procedural Programing 
#### ii- OOP Programming
#### iii- Functional Programming


### `Class`
a class is a blueprint or a template used to create object
```python
class NameClass:
	line 1
	line 2
	
obj = NameClass(arg)
```

### Object or Instance

> it is created from `class` at runtime
> instance are independent of each other
> every object is made up of 2 parts
#### i- Attributes
it is a variable that declared inside a class

Attributes has 2 types
* ###### Class / Shared `Attributes`
* ###### Instance / Normal `Attributes`

#### ii- Methods
it is a function that created inside a class

Methods has 2 types
* ###### Standard `Method`
* ###### Magical `Method`

---

### Class attributes
it is an attribute defined in the class namespace and shared by instances that don't override it with an instance attribute of the same name

#### EX-1
```python
class Student:
	university = "Ataturk University"
	
eqbal = Student()
print(eqbal.university)
print(Student.university)
```

```
Ataturk University
Ataturk University
```

#### EX-2
```python
class Car:
	numberWeels = 4

car1 = Car()
car2 = Car()
car3 = Car()

car1.numberWeels = 3
Car.numberWeels = 2


print(car1.numberWeels)
print(car2.numberWeels)
print(car3.numberWeels)
```

```
3
2
2
```


### Instance attributes
associated with a specific instance of a class
they cannot be accessed until an object is created form the class
```python
class Student:
	university = "Ataturk University"          # class attribute
	
	def __init__(self,name,age):
		self.name = name                       # inastace attribute
		self.age = age                         # inastace attribute

student1 = Student("eqbal",21)                  
student2 = Student("Ahmad",22)                  

print(student1.university , student1.name)
print(student2.university , student2.name)
```

```
Ataturk University eqbal
Ataturk University Ahmad
```


### Standard / Instance Method
it is a function that declare inside a class and it's first parameter must be `self` 
`self` mean this object 

```python
class Student:
	def introduce(self):
		print(id(self))

student1 = Student()
student2 = Student()

student1.introduce()
student2.introduce()
```

```
1723552729136
1723552744784
```

### Magic / Special  Methods 
these methods have special names that every Magical Method has special work to do
> like `__init__` , `__str__` ...

