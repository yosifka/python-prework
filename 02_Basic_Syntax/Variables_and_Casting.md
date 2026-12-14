# Python Variables, Casting & Data Types – Cheatsheet

---

## 1. Variables – Declaring a Variable

A **variable** is a named container that stores a value in memory.  
In Python, you don’t need a keyword like `var` or `let`, and you don’t have to specify the type—you just use `=`:

```python
name = "Ada"       # String (text)
age = 28           # Integer (whole number)
height = 1.68      # Float (decimal number)
is_student = True  # Boolean (True or False)
```

### Reassigning & Multiple Assignment
Python is **dynamically typed**, meaning a variable can be reassigned to a new value (even a different type):

```python
score = 10
score = 20          # Updated to 20

# Assign multiple variables in one line
x, y, z = 1, 2, 3
a = b = 0           # Both a and b start at 0
```

### Variable Naming Rules
* **Must** start with a letter (`a–z`, `A–Z`) or underscore (`_`) — **not** a number (`1st_place` ❌, `first_place` ✅).
* Can only contain letters, numbers, and underscores (`_`) — no spaces or hyphens (`user-name` ❌, `user_name` ✅).
* **Case-sensitive**: `age`, `Age`, and `AGE` are three different variables.
* Cannot be a reserved Python keyword (`if`, `for`, `class`, `True`, etc.).
* **PEP 8 convention:** Use `snake_case` for normal variables (`total_price`) and `UPPER_SNAKE_CASE` for constants (`MAX_RETRIES = 5`).

---

## 2. Casting (Converting Between Data Types)

**Casting** means explicitly converting a value from one data type to another using Python’s built-in functions:

| Function | Converts to | Examples |
| :--- | :--- | :--- |
| `int()` | Integer (whole number) | `int("42")` → `42`, `int(3.9)` → `3` *(cuts off decimal, does not round)* |
| `float()` | Float (decimal number) | `float("3.14")` → `3.14`, `float(5)` → `5.0` |
| `str()` | String (text) | `str(42)` → `"42"`, `str(True)` → `"True"` |
| `bool()` | Boolean (`True`/`False`) | `bool(1)` → `True`, `bool(0)` → `False`, `bool("")` → `False`, `bool("hi")` → `True` |

### Common Casting Examples & Gotchas

```python
# 1. Converting user input (input() always returns a string!)
age = int(input("Enter your age: "))

# 2. Joining text and numbers with + requires str() (or use an f-string instead)
points = 100
print("Score: " + str(points))   # Works
print(f"Score: {points}")        # Cleaner alternative with f-string

# 3. Gotcha: int() cannot directly convert a decimal string
# int("3.14")          # ValueError!
num = int(float("3.14"))  # Convert to float first -> 3
```

---

## 3. Printing the Data Type of a Variable (`type()`)

Use the built-in **`type()`** function inside `print()` to inspect what kind of data a variable currently holds:

```python
name = "Ada"
age = 28
price = 9.99
is_ready = False

print(type(name))      # <class 'str'>
print(type(age))       # <class 'int'>
print(type(price))     # <class 'float'>
print(type(is_ready))  # <class 'bool'>
```

### When is `type()` helpful?
* **Debugging `input()`:** Checking why math isn't working (because `input()` gave you a `str` instead of an `int`).
* **Checking division results:** In Python 3, `/` always produces a `float` (e.g., `print(type(10 / 2))` → `<class 'float'>` because `10 / 2` is `5.0`).

> **Tip:** If you want your *code* to check a variable's type inside an `if` statement, PEP 8 recommends `isinstance()` instead of `type() ==`:
> ```python
> if isinstance(age, int):
>     print("age is an integer!")
> ```
