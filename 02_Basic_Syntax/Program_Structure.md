# Basic Structure of a Python Program – Cheatsheet

Python executes a `.py` file **from top to bottom, one line at a time**. Unlike many other languages, Python does **not** use curly braces `{}` or semicolons `;`—instead, it uses **line breaks** and **indentation** to define structure.

---

## 1. Anatomy of a Typical Python File

Most well-structured Python scripts follow this top-to-bottom order:

```python
"""1. Module docstring: briefly explains what this file does."""

# 2. Imports (external tools and standard library modules)
import math

# 3. Constants (values that don't change, in UPPER_SNAKE_CASE)
PI = 3.14159


# 4. Function and Class definitions (reusable building blocks)
def circle_area(radius):
    """Return the area of a circle given its radius."""
    return PI * (radius ** 2)


def main():
    """Run the main program logic."""
    radius = float(input("Enter radius: "))
    area = circle_area(radius)
    print(f"Area: {area:.2f}")


# 5. Entry point (runs main() only when this file is executed directly)
if __name__ == "__main__":
    main()
```

### Why this order?
Python must **see** an `import`, variable, or `def` function *above* the line where you use it. Defining functions near the top and running them at the bottom guarantees everything is ready when it's called.

---

## 2. Indentation Defines Code Blocks

In Python, a **colon `:`** starts a new block (in `if`, `for`, `while`, `def`, `class`), and **4 spaces of indentation** show which lines belong inside that block.

```python
age = 20

if age >= 18:
    print("You are an adult.")   # Inside the `if` block (4 spaces)
    print("You can vote.")       # Still inside the `if` block
print("Program finished.")       # Outside the `if` block (0 spaces)
```

> **Watch out:** Inconsistent indentation (like mixing 2 spaces, 4 spaces, or tabs) causes an `IndentationError`.

---

## 3. Statements & Line Endings

* **One statement per line**—no semicolons `;` needed.
* **Comments** start with `#` and are ignored by Python.
* **Docstrings** use `"""..."""` to document modules, functions, or classes.

```python
# This is a single-line comment
name = "Ada"
print(name)
```

---

## 4. What Does `if __name__ == "__main__":` Mean?

* When you run a file directly (`python3.12 my_script.py`), Python sets a special built-in variable `__name__` to `"__main__"`.
* When another file **imports** your file (`import my_script`), `__name__` is set to `"my_script"` instead.
* Putting `main()` inside `if __name__ == "__main__":` ensures the program runs when you execute the file directly, **without** accidentally running when another file imports your functions.

---

## 5. Simplest Possible Program vs. Structured Program

For quick exercises and learning, a single line is completely valid:

```python
print("Hello, World!")
```

As your programs grow, organizing them into:
1. **Imports**
2. **Constants**
3. **Functions / Classes**
4. **`if __name__ == "__main__":`**

keeps your code clean, readable, and easy to reuse.
