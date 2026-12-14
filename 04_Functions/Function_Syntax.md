# Python Functions – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Program Structure](../02_Basic_Syntax/Program_Structure.md) · [PEP 8 Style Guide](../01_Getting_Started/PEP8_Style_Guide.md)

A **function** is a reusable block of code that performs a specific task. Instead of copying and pasting the same code over and over, you write it once inside a function and **call** it whenever you need it.

---

## 1. Creating a Function (`def` & `return`)

Use the `def` keyword to define a function. Python does **not** run the code inside yet—it just remembers the function for later.

| Part | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `def` | Define | Keyword that tells Python you are creating a function | `def greet():` |
| Function name | Identifier | Name in `snake_case` (verbs work best, like `calculate_tax`) | `def add_numbers(a, b):` |
| `():` | Header end | Holds optional parameters inside `()` and **must** end with `:` | `def say_hi():` |
| Indented body | Code block | 4-space indented lines that run when the function is called | `    print("Hi!")` |
| `"""..."""` | Docstring | Optional short description of what the function does | `    """Return the sum."""` |
| `return` | Send back output | Exits the function and hands a value back to the caller | `    return a + b` |

```python
def add(a, b):
    """Return the sum of two numbers."""
    return a + b
```

> **`return` vs `print()`:**  
> - `print()` only displays text on the screen—your code **cannot** reuse that value later (the function returns `None`).  
> - `return` sends the actual value back so you can store it in a variable or use it in math!

---

## 2. Using (Calling) a Function

To run a function, write its name followed by parentheses `()`.

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `func()` | Call with no inputs | Runs a function that doesn't require arguments | `say_hi()` |
| `func(val)` | Call with inputs | Runs the function and passes values into it | `greet("Ada")` |
| `res = func(val)` | Capture return value | Runs the function and saves its `return` output in `res` | `total = add(3, 5)` |

```python
def square(number):
    return number ** 2

result = square(4)   # Calls square(4) and stores 16 in `result`
print(result)        # 16
```

---

## 3. Parameters (Inputs in the Definition)

**Parameters** are the placeholder variable names listed inside `()` when you **create** (`def`) the function.

| Type | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| Required parameter | Must be provided | Caller must pass a value for this parameter | `def greet(name):` |
| Multiple parameters | Several inputs | Separated by commas inside `()` | `def area(width, height):` |
| Default parameter | Optional input | Uses a fallback value if the caller doesn't pass one | `def greet(name="World"):` |

```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

print(greet("Ada"))             # Uses default -> "Hello, Ada!"
print(greet("Ada", "Welcome"))  # Overrides default -> "Welcome, Ada!"
```

> **Rule:** Parameters with default values (`greeting="Hello"`) must always come **after** required parameters (`name`).

---

## 4. Arguments (Values Passed When Calling)

**Arguments** are the actual values you pass inside `()` when you **use (call)** the function.

| Type | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| Positional argument | Matched by order | Assigned to parameters in left-to-right order | `describe_pet("dog", "Rex")` |
| Keyword argument | Matched by name | Explicitly names the parameter (`param=value`), so order doesn't matter | `describe_pet(name="Rex", animal="dog")` |

```python
def describe_pet(animal, name):
    print(f"I have a {animal} named {name}.")

# Positional (order matters!)
describe_pet("cat", "Luna")

# Keyword (clearer, order doesn't matter)
describe_pet(name="Luna", animal="cat")
```

### Parameter vs. Argument (Quick Memory Trick)
* **P**arameter = **P**laceholder in the `def` line (`def add(a, b):`)
* **A**rgument = **A**ctual value in the call (`add(3, 5)`)

---

## Handy Notes & Common Gotchas
* **Forgetting `()`:** Writing `greet` without parentheses doesn't run the function—you need `greet()`!
* **PEP 8 spacing:** No spaces around `=` in default parameters or keyword arguments (`def greet(name="Ada"):`, not `name = "Ada"`).
* **Define before calling:** Python reads top to bottom, so `def my_func():` must appear *above* the line where you call `my_func()`.
