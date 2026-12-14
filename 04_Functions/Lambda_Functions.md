# Python Lambda Functions – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Function Syntax](Function_Syntax.md) · [Recursion](Recursion.md)

A **lambda function** is a small, **anonymous** (unnamed), one-line function. It is useful when you need a quick, throwaway function for a single line—most often to pass into another function like `sorted()`, `map()`, or `filter()`.

---

## 1. Lambda Syntax vs. `def`

A lambda has **no `def`**, **no function name**, and **no `return` keyword**—whatever the single expression evaluates to is returned automatically.

| Part | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `lambda` | Keyword | Tells Python you are creating an anonymous one-line function | `lambda x: x + 1` |
| Parameters | Inputs | Zero or more input names separated by commas (no parentheses) | `lambda a, b: a + b` |
| `:` | Separator | Separates the parameters from the expression | `lambda x:` |
| Expression | Body & return | A **single** expression whose result is automatically returned | `x * 2` |

### Side-by-Side Comparison
```python
# Standard function with `def`
def add(a, b):
    return a + b

# Equivalent lambda function
lambda a, b: a + b
```

---

## 2. Common Lambda Patterns

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| 1 parameter | Single input | Takes one input and returns a transformed value | `lambda x: x ** 2` |
| Multiple parameters | Several inputs | Takes comma-separated inputs and combines them | `lambda a, b: a * b` |
| With `if`/`else` | Conditional | Uses a one-line ternary expression to choose a return value | `lambda x: "Even" if x % 2 == 0 else "Odd"` |
| 0 parameters | No inputs | Takes nothing and returns a fixed or computed value | `lambda: "Ready!"` |

```python
# Quick test by wrapping in parentheses and calling it (uncommon, just to see it work)
print((lambda x: x * 2)(5))  # 10
```

---

## 3. Where Lambdas Are Actually Used (`sorted`, `map`, `filter`)

Lambdas shine when another function expects a **function as an argument** (a quick rule) and you don't want to write a full `def` just to use it once.

| Function | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `sorted(..., key=...)` | Custom sort | Tells `sorted()` *what part* of each item to sort by | `sorted(users, key=lambda u: u[1])` |
| `map(func, seq)` | Transform all | Applies the lambda to every item in a sequence | `list(map(lambda x: x * 2, nums))` |
| `filter(func, seq)` | Keep matching | Keeps only items where the lambda returns `True` | `list(filter(lambda x: x > 0, nums))` |

```python
# 1. Sort a list of (name, score) tuples by score (index 1)
scores = [("Ada", 95), ("Leo", 78), ("Mia", 88)]
by_score = sorted(scores, key=lambda item: item[1])
print(by_score)  # [('Leo', 78), ('Mia', 88), ('Ada', 95)]

# 2. Double every number in a list
nums = [1, 2, 3, 4]
doubled = list(map(lambda x: x * 2, nums))
print(doubled)   # [2, 4, 6, 8]

# 3. Keep only even numbers
evens = list(filter(lambda x: x % 2 == 0, nums))
print(evens)     # [2, 4]
```

---

## Handy Notes & Common Gotchas
* **One expression only:** A lambda cannot contain multiple lines, loops (`for`/`while`), or assignments (`x = 5`). If you need more than one expression, use `def`.
* **Never write `return` inside a lambda:** Python returns the expression's result automatically—writing `return` causes a `SyntaxError`.
* **PEP 8 rule:** Don't save a lambda into a variable (like `add = lambda a, b: a + b`). If a function needs a name, always use `def add(a, b):` instead!
