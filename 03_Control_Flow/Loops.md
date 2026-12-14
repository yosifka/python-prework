# Python Loops – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Conditional Statements](Conditional_Statements.md)

Loops let you **repeat a block of code** automatically—either a known number of times (or for every item in a collection) with `for`, or until a condition stops being `True` with `while`.

---

## 1. `for` Loops (Iterating Over Items or Ranges)

Use a `for` loop when you want to go through each item in a sequence (like a `list` or `str`) or repeat something a specific number of times using `range()`.

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `for x in seq:` | Loop over items | Runs the indented block once for each item in `seq` | `for fruit in ["apple", "pear"]:` |
| `range(stop)` | `0` to `stop - 1` | Generates numbers starting at `0` up to (not including) `stop` | `for i in range(5):` *(0, 1, 2, 3, 4)* |
| `range(start, stop)` | `start` to `stop - 1` | Generates numbers from `start` up to (not including) `stop` | `for i in range(1, 6):` *(1, 2, 3, 4, 5)* |
| `range(start, stop, step)` | Count by `step` | Jumps by `step` each time (can be negative to count down) | `for i in range(0, 10, 2):` *(0, 2, 4, 6, 8)* |
| `enumerate(seq)` | Index + item | Gives both the position (`index`) and the `item` on each turn | `for i, name in enumerate(names):` |

```python
# Loop over a list
colors = ["red", "green", "blue"]
for color in colors:
    print(color)

# Repeat 3 times
for step in range(3):
    print(f"Step {step}")
```

---

## 2. `while` Loops (Repeating While a Condition Is `True`)

Use a `while` loop when you **don't know ahead of time** how many repetitions you need—it keeps running as long as the condition stays `True`.

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `while condition:` | Conditional repeat | Checks `condition` before each turn; stops when it becomes `False` | `while count < 5:` |
| `while True:` | Infinite loop (controlled) | Repeats forever until stopped manually by a `break` statement | `while True:` → `if quit: break` |

```python
count = 1

while count <= 3:
    print(f"Count is {count}")
    count += 1  # Crucial! Updates count so the loop eventually stops
```

> **Watch out for Infinite Loops:**  
> If you forget `count += 1`, `count <= 3` stays `True` forever! If your terminal ever gets stuck in an infinite loop, press **`Ctrl + C`** to stop it.

---

## 3. Loop Control (`break`, `continue`, `pass`)

These keywords let you alter how a loop behaves on the fly.

| Keyword | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `break` | Stop the loop | Exits the loop immediately, skipping any remaining turns | `if target_found: break` |
| `continue` | Skip this turn | Skips the rest of the current iteration and jumps to the next turn | `if num < 0: continue` |
| `pass` | Do nothing | A blank placeholder so Python doesn't raise a syntax error | `if todo: pass` |

```python
for num in range(1, 6):
    if num == 3:
        continue  # Skips 3, keeps going
    if num == 5:
        break     # Stops the loop completely at 5
    print(num)
# Output: 1, 2, 4
```

---

## 4. Nested Loops (A Loop Inside a Loop)

You can put one loop inside another. The **inner loop finishes all of its turns** for every **single turn** of the outer loop.

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| Nested `for` | Loop inside loop | Useful for grids, pairs, tables, or lists of lists | `for row in grid:` → `for cell in row:` |

```python
for row in range(1, 3):
    for col in range(1, 4):
        print(f"({row}, {col})", end=" ")
    print()  # New line after each row
# Output:
# (1, 1) (1, 2) (1, 3)
# (2, 1) (2, 2) (2, 3)
```

---

## Handy Notes & `for` vs `while`
* **When to use `for`:** You have a collection (list, string, dictionary) or a known count (`range(10)`).
* **When to use `while`:** You're waiting for something to happen (e.g., valid user `input()`, or a game running until `lives == 0`).
* **`range()` stops one short:** `range(5)` gives `0, 1, 2, 3, 4` (5 numbers total, starting from `0`).
