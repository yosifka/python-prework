# Python Access Modifiers – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Classes and Objects](Classes_and_Objects.md) · [Constructors and Destructors](Constructors_and_Destructors.md)

**Access modifiers** control how attributes and methods inside a class can be accessed from outside the class.

> **Important Python Rule:** Unlike Java or C++, Python does **not** have `public`, `protected`, or `private` keywords. Instead, Python uses **leading underscores (`_` and `__`)** as naming conventions and light protection.

---

## 1. The 3 Access Levels in Python

| Level | Syntax | Meaning | Description | Example |
| :--- | :--- | :--- | :--- | :--- |
| **Public** | `name` | Open to all | Accessible from anywhere (inside the class, subclasses, and outside code) | `self.owner` |
| **Protected** | `_name` *(1 underscore)* | Internal / "hands off" | Convention signaling *"for internal/subclass use only"*—Python won't block you, but you shouldn't touch it directly | `self._pin` |
| **Private** | `__name` *(2 underscores)* | Name-mangled | Python renames it behind the scenes (`_ClassName__name`) to prevent accidental access or subclass name clashes | `self.__balance` |

---

## 2. Example: Public, Protected & Private in Action

```python
class BankAccount:
    def __init__(self, owner, pin, balance):
        self.owner = owner        # Public
        self._pin = pin           # Protected (convention)
        self.__balance = balance  # Private (name-mangled)

    def show_balance(self):
        # Inside the class, all three are directly accessible
        print(f"{self.owner}: ${self.__balance}")


acc = BankAccount("Ada", 1234, 500)

# 1. Public -> works normally
print(acc.owner)        # Ada

# 2. Protected -> works, but frowned upon outside the class
print(acc._pin)         # 1234

# 3. Private -> raises AttributeError!
# print(acc.__balance)  # AttributeError: 'BankAccount' object has no attribute '__balance'

# Correct way: use a public method
acc.show_balance()      # Ada: $500
```

### How Private Name Mangling Works
When you write `self.__balance` inside `BankAccount`, Python quietly renames it to `acc._BankAccount__balance`. It’s not 100% unbreakable security—it’s designed to stop accidental edits and prevent subclasses from accidentally overwriting internal attributes.

---

## 3. Access Modifiers on Methods

The exact same underscore rules apply to **methods** inside a class:

| Method | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `def deposit(self):` | Public method | Intended to be called by anyone using the object | `acc.deposit(50)` |
| `def _validate(self):` | Protected helper | Internal helper method used by the class or its subclasses | `self._validate()` |
| `def __encrypt(self):` | Private method | Name-mangled method meant only for internal use inside this class | `self.__encrypt()` |

---

## Handy Notes & Common Gotchas
* **Dunder methods (`__init__`, `__del__`, `__str__`) are NOT private:** Methods with **two underscores on both sides** are Python's special "dunder" (*double underscore*) methods—never private attributes!
* **`_protected` is a gentleman's agreement:** Python follows the philosophy *"we're all consenting adults here."* A single `_` warns other programmers not to depend on it, without locking them out.
* **Prefer `_` over `__` unless needed:** Most Python developers use a single underscore (`_balance`) for internal data and only use double underscores (`__balance`) when they specifically need name mangling (e.g., to avoid clashes in inheritance).
