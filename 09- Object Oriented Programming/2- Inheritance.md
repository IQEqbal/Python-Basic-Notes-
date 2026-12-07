```python
# parent
class A:
	line 1
	line 2
	
# child 
class B(A):
	line 1
	line 2
```

All attributes and methods of `A` class will be copied in `B` class
we can modify everything that has been copied to `B` class without affecting `A` class

#### EX-1
```python
class A:                     # it has 1 method   (first)
	def first(self):   
		print("A")

class B(A):                 # it has 2 method    (first, second)
	def second(self):
		pirnt("B")
		
class C(B):                # it has 3 method     (first, second, third)
	def third(self):
		print("C")
```


### Multiple Inheritance

```python
class A:
	line 1
	line 2

class B:
	line 1
	line 2
	
class C(A, B):
	line 1
	line 2	
```

#### EX-1
```python
class Flyer:
	def fly(self):
		pirnt("Flying")
		
class Swimmer:
	def swim(self):
		print("swimming")
		
class Duck(Flyer, Swimmer):
	pass
	
duck1 = Duck()
duck1.fly()
duck1.swim()
```

```
Flying
swimming
```



### Method Overriding
Method Overriding occurs when a child class defines a method with the same name as a method inherited from its parent class

```python
class Animal:
	def speak(self):
		print("Animal sound")
		
class Dog(Animal):
	def speak(self):
		print("Woof!")
		
dog1 = Dog()
dog1.speak()
```

```
Woof!
```


