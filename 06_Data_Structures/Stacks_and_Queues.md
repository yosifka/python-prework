# Python Stacks and Queues – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Lists](Lists.md)

**Stacks** and **Queues** are ordered collections defined by **which end you add and remove items from**:
- **Stack = LIFO** (*Last-In, First-Out*): The **newest** item added is the **first** one removed.
- **Queue = FIFO** (*First-In, First-Out*): The **oldest** item added is the **first** one removed.

---

## 1. Stack (LIFO) — Using a Python `list`

A regular Python `list` makes a fast, built-in stack because adding and removing from the **end** are both instant.

| Operation | Stack Term | Description | Example (`s = []`) |
| :--- | :--- | :--- | :--- |
| `s.append(x)` | **Push** | Adds `x` to the top (end) of the stack | `s.append("A")` |
| `s.pop()` | **Pop** | Removes and returns the top (last) item | `top = s.pop()` |
| `s[-1]` | **Peek** | Views the top item without removing it | `s[-1]` |
| `not s` | **Is Empty?** | Returns `True` if the stack has no items | `if not s:` |

```python
history = []

# Push pages onto the stack
history.append("home.html")
history.append("about.html")
history.append("contact.html")

print(history[-1])     # Peek: contact.html
print(history.pop())   # Pop:  contact.html
print(history.pop())   # Pop:  about.html
print(history)         # ['home.html']
```

---

## 2. Queue (FIFO) — Using `collections.deque`

For a queue, you add to the **back** and remove from the **front**. Use **`deque`** (*"deck"*, double-ended queue) from Python's built-in `collections` module—it is much faster than `list.pop(0)` because it doesn't have to shift all remaining items.

| Operation | Queue Term | Description | Example (`q = deque()`) |
| :--- | :--- | :--- | :--- |
| `deque()` | Create queue | Creates an empty double-ended queue | `q = deque()` |
| `q.append(x)` | **Enqueue** | Adds `x` to the back (right end) of the queue | `q.append("Ada")` |
| `q.popleft()` | **Dequeue** | Removes and returns the front (leftmost) item | `first = q.popleft()` |
| `q[0]` | **Peek** | Views the front item without removing it | `q[0]` |
| `not q` | **Is Empty?** | Returns `True` if the queue has no items | `if not q:` |

```python
from collections import deque

line = deque()

# Enqueue (add to back)
line.append("Ada")
line.append("Leo")
line.append("Mia")

# Dequeue (remove from front)
print(line.popleft())  # Ada (first in, first out!)
print(line.popleft())  # Leo
print(list(line))      # ['Mia']
```

---

## 3. Stack vs. Queue at a Glance

| Feature | Stack | Queue |
| :--- | :--- | :--- |
| **Order Rule** | **LIFO** (Last-In, First-Out) | **FIFO** (First-In, First-Out) |
| **Add Item** | `append(x)` (top/end) | `append(x)` (back) |
| **Remove Item** | `pop()` (top/end) | `popleft()` (front) |
| **Best Python Tool** | `list` | `collections.deque` |
| **Common Uses** | Undo/Redo, Browser Back button, Call stack | Print queues, customer support tickets, BFS |

---

## Handy Notes & Common Gotchas
* **Empty `.pop()` / `.popleft()` (`IndexError`):** Calling `.pop()` on `[]` or `.popleft()` on an empty `deque()` crashes with `IndexError`. Always check `if stack:` or `if queue:` first!
* **Avoid `list.pop(0)` for queues:** `list.pop(0)` works on tiny lists, but it's slow on large queues because Python has to shift every remaining element one slot left. Use `deque` instead.
