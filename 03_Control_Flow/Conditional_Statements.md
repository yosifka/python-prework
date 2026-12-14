# Python Conditional Statements – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Operators](../02_Basic_Syntax/Operators.md)

Conditional statements let your program **make decisions**—running different blocks of code depending on whether a condition is `True` or `False`.

---

## 1. Core Keywords (`if`, `elif`, `else`)

Use `if`, `elif`, and `else` to branch your code based on conditions. Python checks them **from top to bottom** and runs **only the first branch** that is `True`.

| Keyword | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `if` | First condition | Starts the conditional check; runs its block if the condition is `True` | `if age >= 18:` |
| `elif` | Else if | Checks another condition only if all previous `if`/`elif` checks were `False` | `elif age >= 13:` |
| `else` | Fallback | Runs when none of the `if` or `elif` conditions were `True` (no condition needed) | `else:` |

```python
score = 85

if score >= 90:
    print("Grade: A")
elif score >= 80:
    print("Grade: B")   # Runs this block and skips the rest
elif score >= 70:
    print("Grade: C")
else:
    print("Grade: F")
```

### Key Rules
* Every `if`, `elif`, and `else` line **must end with a colon `:`**.
* The code inside each branch **must be indented** (4 spaces, per PEP 8).
* You can have one `if`, **zero or more** `elif`s, and **zero or one** `else`.

---

## 2. Combining & Nesting Conditions

You can combine multiple checks on one line using [logical operators](../02_Basic_Syntax/Operators.md), or place an `if` inside another `if` (**nesting**).

| Pattern | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| Compound `if` | Combined check | Uses `and`, `or`, or `not` to test multiple conditions at once | `if age >= 18 and has_id:` |
| Nested `if` | `if` inside `if` | Checks a second condition only after the outer condition is `True` | `if is_logged_in:` → `if is_admin:` |

```python
# Compound condition (cleaner when both checks belong together)
age = 20
has_ticket = True

if age >= 18 and has_ticket:
    print("Welcome to the concert!")

# Nested condition
is_logged_in = True
is_admin = False

if is_logged_in:
    if is_admin:
        print("Welcome, Admin!")
    else:
        print("Welcome, User!")
```

---

## 3. Truthy & Falsy Values

Python can evaluate **any** value in an `if` condition, not just `True` and `False`. Values that act like `False` are **falsy**; everything else is **truthy**.

| Value | Evaluates To | Description | Example |
| :--- | :--- | :--- | :--- |
| `False`, `None` | Falsy (`False`) | Explicitly false or "no value" | `if not winner:` |
| `0`, `0.0` | Falsy (`False`) | Zero numbers are treated as false | `if count:` *(skips if `0`)* |
| `""`, `[]`, `{}`, `()` | Falsy (`False`) | Empty strings or empty collections are treated as false | `if not items:` |
| Non-zero / Non-empty | Truthy (`True`) | Any non-zero number or non-empty string/collection | `if name:` |

```python
name = input("Enter your name: ")

if name:
    print(f"Hello, {name}!")
else:
    print("You didn't type anything.")
```

---

## 4. One-Line Conditional (Ternary Expression)

For simple `if`/`else` value assignments, Python lets you write a compact one-liner.

| Syntax | Meaning | Description | Example |
| :--- | :--- | :--- | :--- |
| `A if cond else B` | Inline `if`/`else` | Picks `A` if `cond` is `True`, otherwise picks `B` | `status = "Adult" if age >= 18 else "Minor"` |

```python
age = 16
ticket_type = "Adult" if age >= 18 else "Youth"
print(ticket_type)  # Youth
```

---

## Handy Notes & Common Gotchas
* **Order matters with `elif`:** Put the **most specific or highest** threshold first. If you check `score >= 70` before `score >= 90`, a score of `95` will match `>= 70` and stop there!
* **Multiple `if`s vs `if`/`elif`:** Use `if` + `elif` when only **one** branch should run; use separate `if` statements when **multiple** independent conditions can all be true at once.
* **Checking `None`:** Always use `if x is None:` rather than `if x == None:`.
