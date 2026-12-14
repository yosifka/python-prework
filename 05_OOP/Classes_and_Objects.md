# Python Classes and Objects – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Function Syntax](../04_Functions/Function_Syntax.md) · [PEP 8 Style Guide](../01_Getting_Started/PEP8_Style_Guide.md)

**Object-Oriented Programming (OOP)** organizes code around **objects** that bundle **data** (attributes) and **behavior** (methods) together.  
A **class** is the blueprint/template, and an **object** (also called an *instance*) is a specific thing created from that class.

---

## 1. Defining a Class & Creating Objects

| Part | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `class Name:` | Define class | Creates a new class blueprint (use `PascalCase` per PEP 8) | `class Dog:` |
| `obj = Name()` | Instantiate | Creates a new object (instance) from the class | `my_dog = Dog()` |
| `isinstance(obj, Name)` | Type check | Returns `True` if `obj` was created from `Name` | `isinstance(my_dog, Dog)` |

```python
class Dog:
    pass  # Empty class placeholder

dog1 = Dog()
dog2 = Dog()
print(type(dog1))            # <class '__main__.Dog'>
print(isinstance(dog1, Dog)) # True
print(dog1 == dog2)          # False (two separate objects in memory)
```

---

## 2. Attributes (Data Inside Classes & Objects)

**Attributes** are variables that belong to a class or an object. You access or change them using **dot notation** (`object.attribute`).

| Type | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| **Class Attribute** | Shared data | Defined directly inside the class; shared by **all** objects of that class | `species = "Canis"` |
| **Instance Attribute** | Object-specific data | Attached to `self` (or a specific object); each object keeps its own value | `dog1.name = "Rex"` |
| `obj.attr` | Dot notation | Reads or updates an attribute on an object | `print(dog1.name)` |

```python
class Dog:
    species = "Canis familiaris"  # Class attribute (shared by all Dogs)

dog1 = Dog()
dog2 = Dog()

dog1.name = "Rex"   # Instance attribute (only on dog1)
dog2.name = "Luna"  # Instance attribute (only on dog2)

print(dog1.name, dog1.species)  # Rex Canis familiaris
print(dog2.name, dog2.species)  # Luna Canis familiaris
```

---

## 3. Methods (Functions Inside a Class) & `self`

A **method** is a function defined inside a class. Every regular method takes **`self`** as its first parameter.

| Concept | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| **Method** | Action on an object | A `def` function written inside a `class` block | `def bark(self):` |
| **`self`** | Current object | Refers to the **specific object** calling the method; Python passes it automatically | `self.name` inside a method |
| `obj.method()` | Call a method | Runs the method on `obj` (don't pass `self` manually!) | `dog1.bark()` |

```python
class Dog:
    def bark(self):
        print(f"{self.name} says: Woof!")

dog1 = Dog()
dog1.name = "Rex"
dog1.bark()  # Python automatically passes `dog1` as `self` -> "Rex says: Woof!"
```

---

## 4. Putting It Together (with `__init__` Preview)

In practice, attributes are usually set automatically when an object is created using the `__init__` constructor (covered next in **Constructors**):

```python
class BankAccount:
    bank_name = "PyBank"  # Class attribute

    def __init__(self, owner, balance=0):
        self.owner = owner      # Instance attribute
        self.balance = balance  # Instance attribute

    def deposit(self, amount):
        self.balance += amount
        print(f"{self.owner}'s new balance: ${self.balance}")


acc1 = BankAccount("Ada", 100)
acc2 = BankAccount("Leo", 50)

acc1.deposit(25)  # Ada's new balance: $125
acc2.deposit(10)  # Leo's new balance: $60
```

---

## Handy Notes & Common Gotchas
* **Forgetting `self`:** Writing `def bark():` inside a class causes a `TypeError` when you call `dog1.bark()`, because Python always passes the object itself as the first argument.
* **Class names use `PascalCase`:** e.g., `BankAccount`, `StudentProfile` (whereas variables/methods use `snake_case`).
* **Forgetting `()` when calling a method:** `dog1.bark` refers to the method itself; `dog1.bark()` actually runs it.
