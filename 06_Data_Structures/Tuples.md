# Python Tuples – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Lists](Lists.md) · [Data Types](../02_Basic_Syntax/Data_Types.md)

A **tuple** is an **ordered, immutable (unchangeable)** collection of items wrapped in parentheses `()`. Like lists, tuples keep order and allow duplicates—but once created, you **cannot** add, remove, or change their items.

---

## 1. Creating, Indexing & Slicing

| Operation | Meaning | Description | Example (`t = (10, 20, 30)`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `(a, b, c)` | Create tuple | Creates a tuple with items in order (`()` for empty) | `coords = (40.7, -74.0)` | `(40.7, -74.0)` |
| `(x,)` | 1-item tuple | **Must** include a trailing comma, otherwise `()` is just math grouping | `single = (5,)` | `(5,)` |
| `len(t)` | Length | Returns the number of items in the tuple | `len(t)` | `3` |
| `t[i]` | Index | Reads item at position `i` (`0` is first, `-1` is last) | `t[0]`, `t[-1]` | `10`, `30` |
| `t[a:b]` | Slice | Returns a new sub-tuple from index `a` up to (not including) `b` | `t[0:2]` | `(10, 20)` |
| `x in t` | Membership | Checks if `x` is inside the tuple (`True`/`False`) | `20 in t` | `True` |

---

## 2. Tuple Packing & Unpacking

Python lets you pack values into a tuple without parentheses and **unpack** them directly into separate variables.

| Pattern | Meaning | Description | Example | Result |
| :--- | :--- | :--- | :--- | :--- |
| `t = 1, 2, 3` | Packing | Creates a tuple without typing parentheses | `point = 3, 4` | `(3, 4)` |
| `a, b = t` | Unpacking | Assigns each item of `t` to its own variable (counts must match) | `x, y = (3, 4)` | `x = 3`, `y = 4` |
| `a, b = b, a` | Swap values | Swaps two variables cleanly in one line using tuple packing/unpacking | `a, b = 1, 2` → `a, b = b, a` | `a = 2`, `b = 1` |
| `a, *rest = t` | Star unpacking | Captures remaining items into a `list` | `first, *rest = (1, 2, 3)` | `first = 1`, `rest = [2, 3]` |

```python
# Functions often return multiple values as a tuple:
def min_max(nums):
    return min(nums), max(nums)

low, high = min_max([4, 9, 2])
print(low, high)  # 2 9
```

---

## 3. Tuple Methods

Because tuples cannot be modified, they only have **two** methods:

| Method | Meaning | Description | Example (`t = (1, 2, 2, 3)`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `t.count(x)` | Count matches | Counts how many times `x` appears in the tuple | `t.count(2)` | `2` |
| `t.index(x)` | Find position | Returns the index of the first `x` (raises `ValueError` if missing) | `t.index(3)` | `3` |

---

## 4. Tuple vs. List (When to Use Which)

| Feature | `list` `[...]` | `tuple` `(...)` | Description |
| :--- | :--- | :--- | :--- |
| **Mutability** | Mutable (changeable) | Immutable (fixed) | Use a tuple when data shouldn't accidentally change |
| **Speed & Memory** | Slightly heavier | Slightly faster & lighter | Tuples are more memory-efficient for fixed data |
| **Dictionary Key** | ❌ Cannot be a key | ✅ Can be a key | Tuples (with immutable items) can be used as `dict` keys |
| **Best For** | Growing/changing collections | Fixed records (coordinates, RGB, dates) | Lists for homogeneous items; tuples for structured records |

---

## Handy Notes & Common Gotchas
* **Single-item tuple trap:** `(5)` is just the integer `5` (`int`). To make a 1-item tuple, you **must** add a comma: `(5,)` (`tuple`).
* **Immutability (`TypeError`):** Trying `t[0] = 99` raises `TypeError: 'tuple' object does not support item assignment`.
* **Mutable items inside a tuple:** A tuple can't swap out its slots, *but* if a slot holds a `list` (e.g., `t = (1, [2, 3])`), you can still mutate that inner list (`t[1].append(4)` → `(1, [2, 3, 4])`).
