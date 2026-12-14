# Python Operators – Cheatsheet

Operators are special symbols that perform calculations, assign values, compare data, or combine conditions.

---

## 1. Arithmetic Operators (Math)

Use arithmetic operators to perform standard mathematical calculations on numbers (`int` and `float`).

| Operator | Name | Description | Example (`a = 7, b = 2`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `+` | Addition | Adds two numbers together (also joins strings) | `a + b` | `9` |
| `-` | Subtraction | Subtracts the right number from the left number | `a - b` | `5` |
| `*` | Multiplication | Multiplies two numbers (or repeats a string) | `a * b` | `14` |
| `/` | Division | Divides left by right; always returns a `float` | `a / b` | `3.5` |
| `//` | Floor Division | Divides and drops the decimal, rounding down | `a // b` | `3` |
| `%` | Modulo | Returns the remainder after division | `a % b` | `1` |
| `**` | Exponentiation | Raises the left number to the power of the right | `a ** b` | `49` |

### Handy Notes
* **Even/Odd check with `%`:** `num % 2 == 0` is `True` when `num` is even.
* **`/` vs `//`:** `10 / 2` gives `5.0` (`float`), while `10 // 2` gives `5` (`int`).
* **Order of operations (PEMDAS):** `()` → `**` → `*`, `/`, `//`, `%` → `+`, `-`.

---

## 2. Assignment Operators (Storing & Updating Values)

Use `=` to assign a value, and compound operators (`+=`, `-=`, etc.) as shorthand to update a variable.

| Operator | Meaning | Description | Example | Same As |
| :--- | :--- | :--- | :--- | :--- |
| `=` | Assign | Stores a value in a variable | `x = 10` | `x = 10` |
| `+=` | Add and assign | Adds a value to `x` and saves the result back into `x` | `x += 3` | `x = x + 3` |
| `-=` | Subtract and assign | Subtracts a value from `x` and saves the result back into `x` | `x -= 3` | `x = x - 3` |
| `*=` | Multiply and assign | Multiplies `x` by a value and saves the result back into `x` | `x *= 3` | `x = x * 3` |
| `/=` | Divide and assign | Divides `x` by a value (as a `float`) and saves the result in `x` | `x /= 3` | `x = x / 3` |
| `//=` | Floor divide and assign | Divides `x` (dropping decimals) and saves the result in `x` | `x //= 3` | `x = x // 3` |
| `%=` | Modulo and assign | Finds the remainder of `x / value` and saves it back into `x` | `x %= 3` | `x = x % 3` |
| `**=` | Exponent and assign | Raises `x` to a power and saves the result back into `x` | `x **= 3` | `x = x ** 3` |

```python
score = 10
score += 5   # score is now 15
score *= 2   # score is now 30
```

---

## 3. Comparison Operators (Comparing Values)

Comparison operators always evaluate to a **Boolean** (`True` or `False`).

| Operator | Meaning | Description | Example (`a = 5, b = 8`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `==` | Equal to | Checks if two values are equal | `a == b` | `False` |
| `!=` | Not equal to | Checks if two values are different | `a != b` | `True` |
| `>` | Greater than | Checks if the left value is strictly larger | `a > b` | `False` |
| `<` | Less than | Checks if the left value is strictly smaller | `a < b` | `True` |
| `>=` | Greater than or equal to | Checks if the left value is larger or the same | `a >= 5` | `True` |
| `<=` | Less than or equal to | Checks if the left value is smaller or the same | `b <= 8` | `True` |

> **Watch out (`=` vs `==`):**  
> - `x = 5` **stores** `5` in `x` (assignment).  
> - `x == 5` **checks** if `x` is equal to `5` (comparison).

*Bonus Python feature:* You can chain comparisons like in math: `10 <= age <= 20`.

---

## 4. Logical Operators (Combining Conditions)

Logical operators combine or flip `True`/`False` values—most often used in `if` statements and `while` loops.

| Operator | Meaning | Description | Example | Result |
| :--- | :--- | :--- | :--- | :--- |
| `and` | Logical AND | `True` only if **both** conditions are `True` | `(5 > 2) and (10 > 3)` | `True` |
| `or` | Logical OR | `True` if **at least one** condition is `True` | `(5 > 2) or (10 < 3)` | `True` |
| `not` | Logical NOT | **Flips** the Boolean (`True` ↔ `False`) | `not (5 > 2)` | `False` |

```python
age = 22
has_id = True

if age >= 18 and has_id:
    print("Allowed to enter")

is_weekend = False
if not is_weekend:
    print("Time to study!")
```

> **Tip:** When mixing `and` and `or`, use parentheses `()` to make your intention obvious (order of precedence is `not` → `and` → `or`).
