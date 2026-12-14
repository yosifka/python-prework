# Python Sets – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Lists](Lists.md) · [Dictionaries](Dictionaries.md)

A **set** is an **unordered, mutable** collection of **unique** items—duplicates are automatically removed. Sets are ideal for removing duplicates from a list, checking membership (`x in s`) very quickly, and comparing groups of items.

---

## 1. Creating Sets & Basic Checks

| Operation | Meaning | Description | Example | Result |
| :--- | :--- | :--- | :--- | :--- |
| `{a, b, c}` | Create set | Creates a set with curly braces (automatically drops duplicates) | `{1, 2, 2, 3}` | `{1, 2, 3}` |
| `set()` | Empty set | Creates an empty set (**must** use `set()`, because `{}` creates a `dict`!) | `empty = set()` | `set()` |
| `set(seq)` | Convert to set | Converts a list/string into a set, removing all duplicates | `set(["a", "b", "a"])` | `{'a', 'b'}` |
| `len(s)` | Count items | Returns the number of unique items in the set | `len({1, 2, 3})` | `3` |
| `x in s` | Membership | Checks if `x` is in the set (`True`/`False`)—much faster than a list | `2 in {1, 2, 3}` | `True` |

---

## 2. Adding & Removing Items

| Method | Meaning | Description | Example (`s = {1, 2}`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `s.add(x)` | Add one item | Adds `x` to the set (does nothing if `x` is already there) | `s.add(3)` | `{1, 2, 3}` |
| `s.update(seq)` | Add multiple | Adds all items from a list, tuple, or another set | `s.update([3, 4])` | `{1, 2, 3, 4}` |
| `s.remove(x)` | Remove (strict) | Removes `x`; raises `KeyError` if `x` is not in the set | `s.remove(2)` | `{1}` |
| `s.discard(x)` | Remove (safe) | Removes `x` if present; does **nothing** (no error) if missing | `s.discard(99)` | `{1, 2}` |
| `s.pop()` | Remove arbitrary | Removes and returns an arbitrary item (since sets are unordered) | `s.pop()` | Removes one item |
| `s.clear()` | Empty set | Removes all items from the set | `s.clear()` | `set()` |

---

## 3. Set Math Operations (`a = {1, 2, 3}`, `b = {3, 4, 5}`)

| Operator / Method | Meaning | Description | Example | Result |
| :--- | :--- | :--- | :--- | :--- |
| `a \| b` or `a.union(b)` | Union | All unique items from **both** sets combined | `a \| b` | `{1, 2, 3, 4, 5}` |
| `a & b` or `a.intersection(b)` | Intersection | Only items present in **both** sets | `a & b` | `{3}` |
| `a - b` or `a.difference(b)` | Difference | Items in `a` that are **not** in `b` | `a - b` | `{1, 2}` |
| `a ^ b` or `a.symmetric_difference(b)` | Symmetric diff | Items in **either** `a` or `b`, but **not both** | `a ^ b` | `{1, 2, 4, 5}` |

```python
# Handy real-world use: deduplicate a list
emails = ["a@x.com", "b@x.com", "a@x.com"]
unique_emails = list(set(emails))
```

---

## Handy Notes & Common Gotchas
* **No indexing (`s[0]` ❌):** Because sets are **unordered**, items don't have positions. Trying `s[0]` raises `TypeError`.
* **Items must be immutable:** You can put `int`, `str`, and `tuple` inside a set, **not** mutable types like `list` or `dict` (`TypeError: unhashable type`).
* **`{}` vs `set()`:** `{}` is an empty **dictionary**; `set()` is an empty **set**.
* **`.remove()` vs `.discard()`:** Prefer `.discard(x)` when you're not sure whether `x` is in the set, so your program doesn't crash with a `KeyError`.
