# Python Error Handling – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Conditional Statements](Conditional_Statements.md) · [Loops](Loops.md)

When something goes wrong while your code is running (like dividing by zero or converting `"abc"` to an `int`), Python stops and raises an **Exception**. **Error handling** lets you catch those exceptions gracefully instead of crashing your program.

---

## 1. Core Keywords (`try`, `except`, `else`, `finally`)

| Keyword | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `try` | Attempt code | Runs the risky code that might cause an error | `try:` → `num = int(text)` |
| `except` | Handle error | Runs **only if** an error happened inside the `try` block | `except ValueError:` |
| `else` | No-error path | Runs **only if** the `try` block succeeded with zero errors *(optional)* | `else:` → `print(num * 2)` |
| `finally` | Always runs | Runs **no matter what** (error or not)—great for cleanup *(optional)* | `finally:` → `file.close()` |

```python
try:
    age = int(input("Enter your age: "))
except ValueError:
    print("That's not a valid whole number!")
else:
    print(f"In 5 years, you'll be {age + 5}.")
finally:
    print("Thanks for using the age checker.")
```

---

## 2. Common Built-in Exceptions

Knowing the most common error names helps you catch the *exact* problem you expect.

| Exception | Meaning | Description | Common Cause |
| :--- | :--- | :--- | :--- |
| `ValueError` | Bad value | Right type of input, but an invalid value | `int("hello")` |
| `TypeError` | Wrong type | Operation used on an incompatible data type | `"age: " + 25` |
| `ZeroDivisionError` | Divide by zero | Attempted to divide a number by `0` | `10 / 0` |
| `IndexError` | Bad index | Tried to access a list position that doesn't exist | `[1, 2][5]` |
| `KeyError` | Missing key | Tried to look up a dictionary key that doesn't exist | `{"a": 1}["b"]` |
| `NameError` | Unknown name | Used a variable or function that hasn't been defined | `print(typo_var)` |
| `FileNotFoundError` | Missing file | Tried to open a file path that doesn't exist | `open("missing.txt")` |

---

## 3. Catching Specific Errors & Reading Details (`as e`)

Always catch **specific** exceptions rather than a blank `except:`—a blank `except:` hides bugs like typos (`NameError`).

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `except ValueError:` | Single error | Catches only `ValueError` | `except ValueError:` |
| `except (ValueError, TypeError):` | Multiple errors | Catches any of the listed exceptions in one block | `except (ValueError, ZeroDivisionError):` |
| `except ValueError as e:` | Capture details | Saves the error message in `e` so you can print or log it | `print(f"Error: {e}")` |

```python
try:
    result = 10 / int(input("Divide 10 by: "))
except ZeroDivisionError:
    print("You can't divide by zero!")
except ValueError as e:
    print(f"Please enter a number. (Details: {e})")
```

---

## 4. Raising Your Own Errors (`raise`)

You can deliberately trigger an exception with `raise` when your code receives invalid data.

| Keyword | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `raise` | Trigger an error | Forces an exception with a helpful custom message | `raise ValueError("Age cannot be negative")` |

```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative.")
    return age
```

---

## Handy Pattern: Safe User Input Loop
Combining a `while True` loop with `try`/`except` keeps asking until the user enters valid data:

```python
while True:
    try:
        age = int(input("Enter your age: "))
        break  # Valid number! Exit the loop
    except ValueError:
        print("Invalid input—please type a whole number.")
```
