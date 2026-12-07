
it is used to initialize attributes 
when we crate an object the `__init__` automatically called

```python
class Car:
	def __init__(self, c, maxSpeed, model):
		self.color = c
		self.maxSpeed = maxSpeed
		self.model = model
		
	def horn(self):
		print("Beeb")
		
my_car = Car("White", 350, "Lamborghini")
his_car = Car("Blue", 170, "Nissan")

print(my_car.color)
my_car.horn()

print(his_car.maxSpeed)
his_car.horn()

my_car.color = "red"        # we can change attributes
print(my_car.color)
```

```
White
Beeb
170
Beeb
red
```