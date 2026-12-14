# Python Dictionaries – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Lists](Lists.md) · [Tuples](Tuples.md) · [Loops](../03_Control_Flow/Loops.md)

A **dictionary (`dict`)** is a **mutable** collection of **`key: value` pairs** wrapped in curly braces `{}`. Instead of looking up items by a numeric index (`0, 1, 2`), you look them up by a unique **key**—super fast and readable!

---

## 1. Creating & Reading Values

| Operation | Meaning | Description | Example (`user = {"name": "Ada", "age": 28}`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `{k: v}` | Create dict | Creates key-value pairs (`{}` creates an empty dictionary) | `ages = {"Ada": 28, "Leo": 22}` | `{'Ada': 28, 'Leo': 22}` |
| `d[key]` | Direct lookup | Returns the value for `key` (raises `KeyError` if `key` doesn't exist) | `user["name"]` | `"Ada"` |
| `d.get(key, default)` | Safe lookup | Returns the value if found, or `default` (`None` if omitted) without crashing | `user.get("role", "Guest")` | `"Guest"` |
| `key in d` | Key check | Checks if `key` exists in the dictionary (`True`/`False`) | `"age" in user` | `True` |
| `len(d)` | Count pairs | Returns the number of `key: value` pairs | `len(user)` | `2` |

---

## 2. Adding, Updating & Removing Pairs

| Operation | Meaning | Description | Example (`user = {"name": "Ada", "age": 28}`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `d[key] = val` | Add or update | Adds a new key-value pair, or overwrites `key` if it already exists | `user["age"] = 29` | `{'name': 'Ada', 'age': 29}` |
| `d.update(other)` | Merge dicts | Adds/updates multiple pairs from another dictionary at once | `user.update({"city": "NYC", "age": 30})` | Adds `city`, updates `age` |
| `d.pop(key)` | Remove & return | Removes `key` and returns its value (can pass a default to avoid `KeyError`) | `user.pop("age")` | Returns `28` |
| `del d[key]` | Delete pair | Deletes `key` and its value in place (`KeyError` if missing) | `del user["age"]` | `{'name': 'Ada'}` |
| `d.clear()` | Empty dict | Removes all pairs from the dictionary | `user.clear()` | `{}` |

---

## 3. Looping Over & Inspecting Dictionaries

| Method | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `d.keys()` | All keys | Returns a view of all keys in the dictionary | `for k in user.keys():` |
| `d.values()` | All values | Returns a view of all values in the dictionary | `for v in user.values():` |
| `d.items()` | All pairs | Returns `(key, value)` tuples—best way to loop over both at once | `for k, v in user.items():` |

```python
scores = {"Ada": 95, "Leo": 88}

for name, score in scores.items():
    print(f"{name}: {score}")
# Output:
# Ada: 95
# Leo: 88
```

---

## 4. Nested Dictionaries & Dict Comprehensions

Dictionaries can hold any value—including lists or other dictionaries:

```python
# Nested dictionary
users = {
    "ada": {"role": "Admin", "active": True},
    "leo": {"role": "Member", "active": False},
}
print(users["ada"]["role"])  # Admin

# Dictionary comprehension (build a dict in one line)
squares = {n: n ** 2 for n in range(1, 4)}
print(squares)  # {1: 1, 2: 4, 3: 9}
```

---

## Handy Notes & Common Gotchas
* **Keys must be unique and immutable:** Keys can be `str`, `int`, `float`, or `tuple`—**never** a `list` or another `dict`. Assigning to an existing key overwrites its old value.
* **`in` checks keys, not values:** `"Ada" in scores` is `True`, whereas `95 in scores` is `False` (use `95 in scores.values()` to check values).
* **`{}` is an empty `dict`, NOT an empty `set`:** To create an empty set, you must write `set()`.
* **Insertion order is preserved:** Since Python 3.7+, dictionaries remember the exact order in which keys were added.
