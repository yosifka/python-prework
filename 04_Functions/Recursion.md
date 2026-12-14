# Python Recursion – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Function Syntax](Function_Syntax.md) · [Loops](../03_Control_Flow/Loops.md)

**Recursion** is when a function **calls itself** to break a big problem down into smaller, identical pieces until it reaches a simple stopping point.

---

## 1. The Two Essential Parts of Every Recursive Function

Every recursive function **must** have both of these parts:

| Part | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| **Base Case** | Stopping condition | The simplest version of the problem that returns an answer directly **without** calling itself | `if n <= 0: return` |
| **Recursive Case** | Self-call step | Calls the same function on a **smaller/simpler input**, moving closer to the base case | `countdown(n - 1)` |

```python
def countdown(n):
    if n <= 0:                 # 1. Base case (stops here!)
        print("Blast off!")
        return
    print(n)
    countdown(n - 1)           # 2. Recursive case (gets closer to 0)

countdown(3)
# Output:
# 3
# 2
# 1
# Blast off!
```

---

## 2. Classic Example: Factorial (`n!`)

Factorial means multiplying a number by every positive integer below it (e.g., `4! = 4 × 3 × 2 × 1 = 24`).

```python
def factorial(n):
    if n <= 1:                      # Base case: 1! = 1
        return 1
    return n * factorial(n - 1)     # Recursive case

print(factorial(4))  # 24
```

### How Python traces `factorial(4)`:
```text
factorial(4)
  = 4 * factorial(3)
  = 4 * (3 * factorial(2))
  = 4 * (3 * (2 * factorial(1)))
  = 4 * (3 * (2 * 1))          <-- Hits base case!
  = 24
```

---

## 3. Recursion vs. Loops

Anything you can write with recursion can also be written with a `for` or `while` loop (and vice versa).

| Approach | Meaning | Description | Best For |
| :--- | :--- | :--- | :--- |
| **Loops (`for`/`while`)** | Iteration | Repeats a block using a counter or condition; uses less memory | Counting, lists, everyday repetition |
| **Recursion** | Self-calling | Function calls itself on smaller subproblems | Tree/folder structures, nested data, divide-and-conquer |

---

## Handy Notes & Common Gotchas
* **Missing Base Case (`RecursionError`):** If your function never reaches a base case (or moves *away* from it, like `n + 1`), Python stops it after ~1,000 calls and raises `RecursionError: maximum recursion depth exceeded`.
* **Forgetting `return` on the recursive call:** In `factorial(n)`, you must write `return n * factorial(n - 1)`—without `return`, the result gets lost and Python returns `None` (`TypeError`).
* **Think "trust the function":** When writing a recursive function, assume `factorial(n - 1)` already gives the right answer, and just ask: *"What do I need to do with `n`?"*
