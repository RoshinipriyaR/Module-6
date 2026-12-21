# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
````
# 1. Define the Fish class with a type() method
class Fish:
    def type(self):
        print("fish")

# 2. Define the Shark subclass and override the type() method
class Shark(Fish):
    def type(self):
        print("shark")

# 3. Create an instance of the Fish class
obj_goldfish = Fish()

# 4. Create an instance of the Shark class
obj_hammerhead = Shark()

# 5. Iterate over both objects using a for loop
for animal in (obj_goldfish, obj_hammerhead):
    # 6. Call the type() method using the loop variable
    animal.type()

````
## OUTPUT
````
fish
shark

````
## RESULT
Thus, the Python program demonstrating class inheritance and method overriding using the `Fish` and `Shark` classes has been executed successfully, and the expected output was verified.
