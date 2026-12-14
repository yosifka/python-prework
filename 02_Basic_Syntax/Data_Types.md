# Python Data Types – Cheatsheet

Every value in Python has a **data type**, which tells Python what kind of data it is and what operations you can do with it (for example, you can multiply numbers, or uppercase text).

---

## 1. Quick Reference Table

| Data Type | Category | Example | Mutable? |
| :--- | :--- | :--- | :--- |
| `int` | Whole number | `42`, `-7`, `0` | Immutable |
| `float` | Decimal number | `3.14`, `-0.5`, `2.0` | Immutable |
| `complex` | Complex number | `3 + 4j` | Immutable |
| `str` | Text | `"hello"`, `'Python'` | Immutable |
| `bool` | Truth value | `True`, `False` | Immutable |
| `NoneType` | Empty / No value | `None` | Immutable |
| `list` | Ordered collection | `[1, "two", 3.0]` | **Mutable** |
| `tuple` | Ordered, fixed collection | `(10, 20)` | Immutable |
| `range` | Number sequence | `range(5)` | Immutable |
| `dict` | Key-value pairs | `{"name": "Ada", "age": 28}` | **Mutable** |
| `set` | Unique items (unordered) | `{1, 2, 3}` | **Mutable** |

---

## 2. Numeric Types (`int`, `float`, `complex`)

* **`int` (Integer):** Whole numbers with no decimal point (can be positive, negative, or `0`). Python integers can be arbitrarily large.
* **`float` (Floating-Point):** Numbers with a decimal point (or in scientific notation like `1.5e2` = `150.0`).
* **`complex`:** Numbers with a real and imaginary part using `j` (e.g., `2 + 3j`)—mostly used in math/engineering.

```python
count = 10          # int
price = 19.99       # float
result = 10 / 2     # 5.0 -> float! (Single `/` division always returns a float)
whole = 10 // 3     # 3   -> int (Floor division drops the decimal)
```

---

## 3. Text Type (`str`)

A **string (`str`)** is a sequence of characters wrapped in single `'...'`, double `"..."`, or triple `"""..."""` quotes (for multi-line text).

```python
greeting = "Hello!"
letter = 'A'
multi_line = """Line 1
Line 2"""
```

* You can **index** characters starting at `0`: `greeting[0]` → `'H'`.
* Strings are **immutable**: you can't change one letter in place (`greeting[0] = "J"` ❌), you create a new string instead.

---

## 4. Boolean Type (`bool`)

Booleans represent only two values: **`True`** or **`False`** (always capitalized!).  
They are the result of comparisons and power `if` statements and loops.

```python
is_sunny = True
has_ticket = False
is_adult = 20 >= 18  # True
```

---

## 5. `None` (`NoneType`)

**`None`** represents the absence of a value (like "nothing here yet" or "empty"). It is **not** the same as `0`, `False`, or `""`.

```python
winner = None  # No winner yet

if winner is None:
    print("The game is still in progress.")
```

---

## 6. Collection Types (Preview)

You'll dive deeper into these in the **Built-in Data Structures** section, but here's how to recognize them:

```python
# list: ordered, changeable, allows duplicates
fruits = ["apple", "banana", "apple"]

# tuple: ordered, unchangeable, allows duplicates
coordinates = (40.7, -74.0)

# dict (dictionary): key -> value pairs, changeable
student = {"name": "Ada", "grade": "A"}

# set: unordered, changeable, NO duplicates
unique_ids = {101, 102, 103}
```

---

## 7. Mutable vs. Immutable (Key Concept)

* **Immutable** (`int`, `float`, `str`, `bool`, `tuple`, `None`):  
  The value itself **cannot be altered** once created. Reassigning a variable (`x = x + 1`) points the name `x` to a brand-new value.
* **Mutable** (`list`, `dict`, `set`):  
  You **can** add, remove, or change items inside the collection without creating a whole new object (e.g., `fruits.append("cherry")`).

---

## 8. Checking a Data Type

```python
x = 3.14
print(type(x))              # <class 'float'>
print(isinstance(x, float)) # True
```
