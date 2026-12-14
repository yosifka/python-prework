# Python Constructors and Destructors – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Classes and Objects](Classes_and_Objects.md)

In Python classes, **constructors** and **destructors** are special "dunder" (*double underscore*) methods that run automatically at the **birth** and **destruction** of an object.

---

## 1. Constructors (`__init__`)

A **constructor** (`__init__`) is a special method that runs **automatically** the moment you create a new object. Its job is to set up the object's initial attributes.

| Part | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `def __init__(self, ...):` | Constructor method | Special method name (2 underscores before & after `init`) called on creation | `def __init__(self, name):` |
| `self` | The new object | Always the first parameter; refers to the object being created | `self.name = name` |
| `ClassName(args)` | Triggers `__init__` | Passing arguments to the class automatically sends them to `__init__` | `dog1 = Dog("Rex", 3)` |

```python
class Dog:
    def __init__(self, name, age):
        self.name = name  # Sets instance attribute `name`
        self.age = age    # Sets instance attribute `age`

dog1 = Dog("Rex", 3)      # Automatically calls __init__(dog1, "Rex", 3)
print(dog1.name, dog1.age)  # Rex 3
```

---

## 2. Common Constructor Patterns

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| **Parameterized** | Requires inputs | Caller must pass starting values when creating the object | `def __init__(self, name, age):` |
| **With Defaults** | Optional inputs | Uses fallback values if the caller omits some arguments | `def __init__(self, name, age=0):` |
| **Default (No Args)** | Fixed setup | Takes only `self`; sets the same starting attributes for every object | `def __init__(self):` → `self.hp = 100` |

```python
class Player:
    def __init__(self, username, level=1):
        self.username = username
        self.level = level

p1 = Player("Ada")        # Uses default level=1
p2 = Player("Leo", 5)     # Overrides level to 5
```

---

## 3. Destructors (`__del__`)

A **destructor** (`__del__`) is a special method that runs automatically right before an object is **destroyed** (removed from memory by Python's garbage collector).

| Part | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `def __del__(self):` | Destructor method | Runs when an object has no remaining references or the program ends | `def __del__(self):` |
| `del obj` | Remove reference | Deletes the variable name; triggers `__del__` if no other variable points to it | `del dog1` |

```python
class Connection:
    def __init__(self, name):
        self.name = name
        print(f"Opened connection: {self.name}")

    def __del__(self):
        print(f"Closed connection: {self.name}")


conn = Connection("Database")  # Output: Opened connection: Database
del conn                       # Output: Closed connection: Database
```

---

## 4. Full Object Lifecycle Example

```python
class Task:
    def __init__(self, title):
        self.title = title
        print(f"[Created] {self.title}")

    def run(self):
        print(f"[Running] {self.title}")

    def __del__(self):
        print(f"[Destroyed] {self.title}")


t = Task("Backup")  # 1. __init__ runs
t.run()             # 2. Regular method runs
del t               # 3. __del__ runs
```

---

## Handy Notes & Common Gotchas
* **Double underscores:** It's `__init__` and `__del__` (two `_` on each side), **not** `_init_` or `init`.
* **Never `return` a value from `__init__`:** `__init__` must return `None` (no `return` statement). Returning anything else raises a `TypeError`.
* **Don't rely on `__del__` for critical cleanup:** Python decides *when* to garbage-collect objects, so `__del__` timing isn't always immediate. For files or network connections, Python prefers `with` statements (context managers).
* **Under the hood:** Python actually creates the blank object with `__new__` first, then initializes it with `__init__`—in everyday Python, `__init__` is the constructor you'll write 99% of the time.
