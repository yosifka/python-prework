# Python Polymorphism – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Classes and Objects](Classes_and_Objects.md) · [Inheritance](Inheritance.md)

**Polymorphism** literally means **"many forms."** In Python, it means the **same function, method name, or operator** can work on **different types of objects**, with each type responding in its own way.

---

## 1. Built-in Polymorphism (Functions & Operators)

You have already been using polymorphism with Python’s built-in tools:

| Example | Same Tool | Behavior by Type | Description |
| :--- | :--- | :--- | :--- |
| `len("hello")` → `5` | `len()` | Counts characters in a `str` | One function works on many container types |
| `len([1, 2, 3])` → `3` | `len()` | Counts items in a `list` | Same `len()` call, different data type |
| `2 + 3` → `5` | `+` | Adds two numbers together | Performs arithmetic on `int`/`float` |
| `"Hi " + "Ada"` → `"Hi Ada"` | `+` | Joins two strings together | Same `+` operator, different behavior for `str` |

---

## 2. Polymorphism with Inheritance (Method Overriding)

When multiple child classes inherit from the same parent and **override** the same method name, you can loop over all of them and call that method uniformly without checking their exact types.

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| **Shared interface** | Same method name | Parent defines `speak()`, and each child implements its own version | `Dog.speak()`, `Cat.speak()` |
| **Uniform loop** | Treat objects alike | Calls `animal.speak()` without needing `if isinstance(...)` checks | `for a in animals: a.speak()` |

```python
class Animal:
    def speak(self):
        print("...")


class Dog(Animal):
    def speak(self):
        print("Woof!")


class Cat(Animal):
    def speak(self):
        print("Meow!")


animals = [Dog(), Cat()]
for animal in animals:
    animal.speak()  # Same call, different behavior!
# Output:
# Woof!
# Meow!
```

---

## 3. Polymorphism Without Inheritance (Duck Typing)

In Python, two completely **unrelated** classes can still be used polymorphically as long as they both define the same method name. This is called **duck typing** (*"if it has a `.speak()` method, Python can call it"*).

| Concept | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| **Duck Typing** | Behavior over lineage | Python only checks whether the object *has* the method you're calling, not its parent class | `Car` and `Bicycle` both having `.move()` |

```python
class Car:
    def move(self):
        print("Driving on the road")


class Boat:
    def move(self):
        print("Sailing on the water")


def travel(vehicle):
    vehicle.move()  # Works for ANY object that has a .move() method


travel(Car())   # Driving on the road
travel(Boat())  # Sailing on the water
```

---

## Handy Notes & Common Gotchas
* **Missing method (`AttributeError`):** With duck typing, if you pass an object that doesn't have `.move()` into `travel()`, Python raises an `AttributeError`.
* **No traditional method overloading:** Unlike Java/C++, Python does **not** let you define two methods with the same name and different parameter counts in the same class (the second one overwrites the first). Use **default parameters** (`def add(a, b, c=0):`) instead!
* **Customizing operators:** You can even make `+` or `len()` work on your own classes using special dunder methods like `__add__` and `__len__`.
