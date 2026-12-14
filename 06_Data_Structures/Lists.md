# Python Lists – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [String Methods](String_Methods.md) · [Loops](../03_Control_Flow/Loops.md)

A **list** is an **ordered, mutable (changeable)** collection of items wrapped in square brackets `[]`. Lists can hold any data type, allow duplicates, and can be modified in place.

---

## 1. Creating, Indexing & Slicing

| Operation | Meaning | Description | Example (`nums = [10, 20, 30, 40]`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `[a, b, c]` | Create list | Creates a list with items in a specific order (`[]` for empty) | `fruits = ["apple", "pear"]` | `['apple', 'pear']` |
| `len(lst)` | Length | Returns the number of items in the list | `len(nums)` | `4` |
| `lst[i]` | Index | Reads item at position `i` (`0` is first, `-1` is last) | `nums[0]`, `nums[-1]` | `10`, `40` |
| `lst[a:b]` | Slice | Returns a new sub-list from index `a` up to (not including) `b` | `nums[1:3]` | `[20, 30]` |
| `lst[i] = val` | Update item | Replaces the item at index `i` in place | `nums[0] = 99` | `[99, 20, 30, 40]` |
| `x in lst` | Membership | Checks if `x` is in the list (`True`/`False`) | `20 in nums` | `True` |

---

## 2. Adding & Removing Items

Because lists are **mutable**, these methods change the list **directly in place** (and return `None`, except `.pop()`).

| Method | Meaning | Description | Example (`a = [1, 2]`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `lst.append(x)` | Add to end | Adds a single item `x` to the end of the list | `a.append(3)` | `[1, 2, 3]` |
| `lst.insert(i, x)` | Insert at index | Inserts `x` at index `i`, shifting later items right | `a.insert(0, 9)` | `[9, 1, 2]` |
| `lst.extend(seq)` | Add multiple | Appends all items from another list/sequence individually | `a.extend([3, 4])` | `[1, 2, 3, 4]` |
| `lst.remove(x)` | Remove by value | Removes the **first** occurrence of `x` (raises `ValueError` if missing) | `a.remove(2)` | `[1]` |
| `lst.pop(i)` | Remove & return | Removes and **returns** item at index `i` (default: last item) | `a.pop()` | Returns `2`, `a` is `[1]` |
| `lst.clear()` | Empty list | Removes all items from the list | `a.clear()` | `[]` |

---

## 3. Sorting, Reversing & Searching

| Tool | Meaning | Description | Example (`n = [3, 1, 2]`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `lst.sort()` | Sort in place | Sorts the list itself (use `reverse=True` for descending); returns `None` | `n.sort()` | `n` becomes `[1, 2, 3]` |
| `sorted(lst)` | New sorted list | Built-in function that returns a **new** sorted list without changing `lst` | `sorted(n)` | Returns `[1, 2, 3]` |
| `lst.reverse()` | Reverse in place | Reverses the order of items in `lst` directly | `n.reverse()` | `n` becomes `[2, 1, 3]` |
| `lst.index(x)` | Find position | Returns the index of the first `x` (raises `ValueError` if missing) | `n.index(1)` | `1` |
| `lst.count(x)` | Count matches | Counts how many times `x` appears in the list | `[1, 1, 2].count(1)` | `2` |

---

## 4. List Comprehensions (Pythonic Shortcut)

A compact, readable way to build a new list from an existing sequence (often cleaner than `map()` and `filter()`).

| Pattern | Meaning | Description | Example | Result |
| :--- | :--- | :--- | :--- | :--- |
| `[expr for x in seq]` | Transform all | Applies `expr` to every item in `seq` | `[x * 3 for x in [1, 2, 3]]` | `[3, 6, 9]` |
| `[expr for x in seq if cond]` | Filter & transform | Keeps only items where `cond` is `True` | `[x for x in [5, 20, 8] if x > 10]` | `[20]` |

---

## Handy Notes & Common Gotchas
* **Don't assign `lst = lst.append(x)` or `lst = lst.sort()`!** Both `.append()` and `.sort()` modify the list in place and return `None`, so assigning them wipes out your list variable!
* **`append` vs. `extend`:** `[1, 2].append([3, 4])` gives `[1, 2, [3, 4]]` (a nested list), whereas `[1, 2].extend([3, 4])` gives `[1, 2, 3, 4]`.
* **Copying a list:** `b = a` does **not** make a copy—both names point to the *same* list! Use `b = a.copy()` (or `b = a[:]`) to make an independent copy.
* **`IndexError`:** Accessing `nums[10]` on a 4-item list raises an `IndexError`.
