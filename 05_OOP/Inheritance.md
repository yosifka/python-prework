# Python Inheritance – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Classes and Objects](Classes_and_Objects.md) · [Constructors and Destructors](Constructors_and_Destructors.md)

**Inheritance** lets a new class (**child / subclass**) automatically inherit attributes and methods from an existing class (**parent / superclass**), so you can reuse code and extend or customize behavior without repeating yourself.

---

## 1. Basic Inheritance Syntax

Put the parent class name inside parentheses `()` when defining the child class.

| Part | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `class Parent:` | Base / Superclass | The original class whose attributes and methods are shared | `class Animal:` |
| `class Child(Parent):` | Derived / Subclass | Inherits everything from `Parent` and can add its own features | `class Dog(Animal):` |
| `isinstance(obj, Parent)` | Instance check | Returns `True` if `obj` is an instance of `Child` **or** `Parent` | `isinstance(rex, Animal)` → `True` |
| `issubclass(Child, Parent)` | Class check | Returns `True` if `Child` inherits from `Parent` | `issubclass(Dog, Animal)` → `True` |

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def eat(self):
        print(f"{self.name} is eating.")


class Dog(Animal):  # Dog inherits __init__ and eat() from Animal
    def bark(self):
        print(f"{self.name} says Woof!")


rex = Dog("Rex")
rex.eat()   # Inherited from Animal -> "Rex is eating."
rex.bark()  # Defined on Dog        -> "Rex says Woof!"
```

---

## 2. Method Overriding & `super()`

A child class can **override** (replace) a parent method by defining a method with the **same name**, or **extend** it using **`super()`**.

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| **Method Overriding** | Replace behavior | Child defines a method with the same name as the parent to customize it | `def speak(self):` in `Dog` |
| **`super().__init__(...)`** | Call parent constructor | Runs the parent's `__init__` inside the child's `__init__` so parent attributes still get set | `super().__init__(name)` |
| **`super().method()`** | Call parent method | Runs the parent's version of a method before/after adding extra child logic | `super().eat()` |

```python
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        print("Some generic sound")


class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)  # Sets self.name using Animal's __init__
        self.breed = breed      # Adds Dog-specific attribute

    def speak(self):            # Overrides Animal.speak()
        print(f"{self.name} ({self.breed}) barks!")


rex = Dog("Rex", "Labrador")
rex.speak()  # Rex (Labrador) barks!
```

---

## 3. Types of Inheritance

| Type | Structure | Description | Example |
| :--- | :--- | :--- | :--- |
| **Single** | `Parent` → `Child` | One child inherits from one parent (most common) | `class Dog(Animal):` |
| **Multilevel** | `A` → `B` → `C` | A chain of inheritance (grandchild inherits from child and parent) | `class Puppy(Dog):` |
| **Multiple** | `A, B` → `Child` | One child inherits from two or more parent classes | `class FlyingFish(Fish, Bird):` |

*(With multiple inheritance, Python uses **MRO** — Method Resolution Order — searching left-to-right from `Fish` then `Bird` if both have a method with the same name.)*

---

## Handy Notes & Common Gotchas
* **Forgetting `super().__init__(...)`:** If you write `__init__` in a child class *without* calling `super().__init__(...)`, the parent's `__init__` is **skipped** and its attributes (like `self.name`) won't be created!
* **Don't pass `self` to `super()`:** Write `super().__init__(name)`, **not** `super().__init__(self, name)`.
* **"Is-a" rule of thumb:** Use inheritance when `Child` **is a** type of `Parent` (`Dog` is an `Animal`). If it's "has-a" (`Car` has an `Engine`), store an `Engine` attribute instead!
