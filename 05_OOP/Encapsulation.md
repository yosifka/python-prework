# Python Encapsulation – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Classes and Objects](Classes_and_Objects.md) · [Access Modifiers](Access_Modifiers.md)

**Encapsulation** is the OOP principle of **bundling data (attributes) and methods together inside a class**, while **restricting direct access** to internal data so outside code can only read or change it through safe, controlled methods.

---

## 1. Core Ideas of Encapsulation

| Concept | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| **Bundling** | Data + behavior | Groups related attributes and methods inside one class | `class BankAccount:` |
| **Data Hiding** | Protect internals | Marks internal attributes as `_protected` or `__private` | `self.__balance = 0` |
| **Controlled Access** | Safe updates | Uses methods to validate changes before updating an attribute | `acc.deposit(50)` |

---

## 2. Classic Approach: Getters & Setters

Instead of letting outside code do `acc.__balance = -500` directly, you hide the attribute (`__balance`) and provide **getter** (read) and **setter** (validated write) methods.

| Method Type | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| **Getter** | Read value | Safely returns the internal attribute's value | `def get_balance(self):` |
| **Setter** | Update with checks | Validates the new value before updating the internal attribute | `def set_balance(self, amount):` |

```python
class BankAccount:
    def __init__(self, balance=0):
        self.__balance = balance  # Private attribute

    def get_balance(self):
        return self.__balance

    def deposit(self, amount):
        if amount <= 0:
            print("Deposit must be positive!")
            return
        self.__balance += amount


acc = BankAccount(100)
acc.deposit(50)
print(acc.get_balance())  # 150
acc.deposit(-20)          # Blocked! -> "Deposit must be positive!"
```

---

## 3. The Pythonic Way: `@property`

In Python, you can use **`@property`** so outside code still looks like simple attribute access (`acc.balance = 200`), while validation code still runs automatically behind the scenes.

| Decorator | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `@property` | Getter property | Lets you read `obj.attr` like an attribute while running a method | `@property` → `def balance(self):` |
| `@attr.setter` | Setter property | Runs validation automatically when someone writes `obj.attr = value` | `@balance.setter` |

```python
class BankAccount:
    def __init__(self, balance=0):
        self._balance = balance  # Protected internal storage

    @property
    def balance(self):
        return self._balance

    @balance.setter
    def balance(self, value):
        if value < 0:
            raise ValueError("Balance cannot be negative!")
        self._balance = value


acc = BankAccount(100)
print(acc.balance)   # 100 (runs the @property getter)
acc.balance = 250    # Runs the @balance.setter -> updates _balance to 250
# acc.balance = -10  # Raises ValueError!
```

---

## Handy Notes & Common Gotchas
* **Access Modifiers vs. Encapsulation:** [Access Modifiers](Access_Modifiers.md) (`_` / `__`) are the *syntax tools*; **encapsulation** is the *design goal* of protecting an object's state from invalid changes.
* **Watch out for infinite recursion in `@property`:** Always store the real data in `self._balance` (with an underscore), **not** `self.balance` inside the `balance` getter/setter—otherwise `self.balance = value` calls the setter over and over until `RecursionError`!
* **Use `@property` in Python:** While `get_x()` / `set_x()` is common in Java/C++ (and beginner exercises), `@property` is the clean Pythonic standard.
