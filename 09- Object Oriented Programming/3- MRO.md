### MRO - Method Resolution Order
MRO is the order in which Python searches classes whin looking for a method or attribute

```python
class A:
	def show(self):
		print("A")

class B(A):
	def show(self):
		print("B")
		
class C(B):
	pass
	
C.mro()
```

```
[<class '__main__.C'>, <class '__main__.B'>, <class '__main__.A'>, <class 'object'>]
```
>   `C` ---> `B` ---> `A` ---> `object`   it mean we can access to those class with `C` class

### MRO in Multiple Inheritance

```python
class A:
	def show(self):
		print("A")
		
class B:
	def show(self):
		print("B")
		
class C(A,B):
	pass
	
class D(B,A):
	pass
	
c = C()
c.show()

d = D()
d.show()
```

```
A
B
```

### `super()` 
it is used to access the parent class's methods in the child class
```python
class A:
	def show(self):
		print("A")
		
class B(A):
	def show(self):
		print("B")
		super().show()
		
class C(A):
	def show(self):
		print("C")
		super().show()
		
c = C()
c.show()		
```

```
C
A
```