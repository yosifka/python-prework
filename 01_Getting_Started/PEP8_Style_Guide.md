# PEP 8 – Python Style Guide Cheatsheet

> **What is PEP 8?**  
> PEP 8 (*Python Enhancement Proposal 8*) is the official style guide for Python code. Following it makes your code clean, readable, and consistent with what other Python developers write.

---

## 1. Indentation & Line Length

* **Use 4 spaces per indentation level** (never mix tabs and spaces).
* **Max line length:** **79 characters** for code, **72 characters** for comments and docstrings.
* **Wrapping long lines:** Break lines inside parentheses `()`, brackets `[]`, or braces `{}` rather than using backslashes `\`.

```python
# Good
def send_message(
    recipient,
    subject,
    body,
    priority="normal",
):
    pass

# Good (aligned with opening delimiter)
result = some_function(arg_one, arg_two,
                       arg_three, arg_four)
```

---

## 2. Blank Lines

* **2 blank lines** before and after top-level functions and classes.
* **1 blank line** between methods inside a class.
* Use single blank lines sparingly inside functions to group logical steps.

```python
def first_function():
    pass


def second_function():
    pass


class MyClass:
    def method_one(self):
        pass

    def method_two(self):
        pass
```

---

## 3. Imports

* Put all imports at the **top of the file**.
* Put **one import per line** for `import` statements (multiple items from the same module with `from ... import ...` is fine).
* Group imports in this order, separated by a blank line:
  1. Standard library (`math`, `os`, `datetime`)
  2. Third-party packages (`requests`, `numpy`)
  3. Your own local modules
* Avoid wildcard imports (`from module import *`).

```python
# Good
import os
import sys

from math import sqrt, pi

# Avoid
import os, sys
from math import *
```

---

## 4. Naming Conventions

| Type | Convention | Example |
| :--- | :--- | :--- |
| Variables | `snake_case` | `user_age`, `total_price` |
| Functions & Methods | `snake_case` | `calculate_tax()`, `get_name()` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_ATTEMPTS = 3`, `PI = 3.14159` |
| Classes | `PascalCase` (CapWords) | `BankAccount`, `StudentRecord` |
| Modules (files) | `short_lowercase` | `utils.py`, `data_loader.py` |
| Internal / "private" | `_leading_underscore` | `_helper_function()` |

* **Avoid** single-letter names `l` (lowercase L), `O` (uppercase o), and `I` (uppercase i)—they look like `1` and `0`.

---

## 5. Whitespace

### Where to put spaces
* Around assignment and math/comparison operators: `x = 1`, `total = a + b`, `if count >= 10:`
* After a comma, colon, or semicolon: `[1, 2, 3]`, `{"name": "Ada"}`

### Where NOT to put spaces
* Inside parentheses, brackets, or braces: `func(a, b)`, `items[0]`
* Before a comma, colon, or function call parentheses: `print("Hi")`, not `print ("Hi")`
* Around `=` in **default parameter values** or **keyword arguments**:

```python
# Good
def greet(name="World"):
    print(f"Hello, {name}!")

greet(name="Alice")

# Avoid
def greet(name = "World"):
    print( f"Hello, { name }!" )
```

---

## 6. Quotes

* Both single `'hello'` and double `"hello"` quotes are valid in Python.
* Pick one style and stay consistent, except when switching avoids escaping quotes inside a string (e.g., `"It's sunny"`).
* Always use **triple double-quotes** `"""..."""` for docstrings.

---

## 7. Comments & Docstrings

* **Block & inline comments:** Start with `# ` (a hash followed by a single space).
* **Inline comments:** Put at least **2 spaces** before `#`. Use them sparingly and explain *why*, not *what*.
* **Docstrings:** Write a short `"""Summary."""` right under a function or class definition to describe what it does.

```python
def add(a, b):
    """Return the sum of two numbers."""
    return a + b  # Keep it simple
```

---

## 8. Common Pythonic Idioms

```python
# Comparing to None -> use `is` / `is not`, not `==`
if value is None:
    print("No value")

# Booleans -> don't compare with == True or == False
if is_logged_in:
    print("Welcome!")

# Empty lists, strings, dicts -> check truthiness directly
if not my_list:
    print("The list is empty")

# Type checking -> use isinstance() instead of type() ==
if isinstance(age, int):
    print("age is an integer")
```
