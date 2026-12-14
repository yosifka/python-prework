# Python Input and Output – Cheatsheet

**Input** is how your program receives data from the user (usually via the keyboard), and **Output** is how your program displays results back (usually in the terminal/console).

---

## 1. Output with `print()`

Use `print()` to display text, numbers, or variables.

```python
print("Hello, World!")

name = "Ada"
age = 25
print(name)
print("Name:", name, "Age:", age)  # Prints multiple items separated by a space
```

### Useful `print()` options: `sep` and `end`
* **`sep`** changes what goes *between* multiple items (default is a single space `" "`).
* **`end`** changes what goes at the *end* of the line (default is a newline `"\n"`).

```python
print("2026", "12", "13", sep="-")   # Output: 2026-12-13

print("Loading", end="...")          # Stays on the same line
print("Done!")                       # Output: Loading...Done!
```

---

## 2. Formatting Output with f-strings (Recommended)

Put an `f` before the quotes and place variables or expressions inside `{}`:

```python
name = "Ada"
score = 95
print(f"Hi {name}, your score is {score}!")
# Output: Hi Ada, your score is 95!

# You can also do math directly inside {}
price = 12.5
qty = 3
print(f"Total: ${price * qty}")
# Output: Total: $37.5
```

### Handy number formatting
```python
pi = 3.1415926
print(f"Rounded: {pi:.2f}")     # 2 decimal places -> Rounded: 3.14

big_num = 1000000
print(f"Users: {big_num:,}")    # Thousands comma  -> Users: 1,000,000
```

---

## 3. Input with `input()`

Use `input()` to pause the program and wait for the user to type something and press **Enter**.

```python
name = input("What is your name? ")
print(f"Nice to meet you, {name}!")
```

> **Important Rule:** `input()` **ALWAYS** returns a **string (`str`)**—even if the user types a number like `42`!

```python
age = input("How old are you? ")  # User types 20
print(type(age))                  # <class 'str'>  (it's text, not a number!)
```

---

## 4. Converting Input to Numbers (`int` and `float`)

Because `input()` returns text, you must convert it before doing math:

* **`int(...)`** → converts to a whole number (integer)
* **`float(...)`** → converts to a decimal number

```python
# Whole number
age = int(input("Enter your age: "))
print(f"Next year you will be {age + 1}.")

# Decimal number
price = float(input("Enter the price: "))
print(f"With 10% tax: {price * 1.10:.2f}")
```

> **Watch out:** If the user types `"abc"` when your code expects `int(...)`, Python will raise a `ValueError` (you'll learn how to catch that in the **Error Handling** section!).

---

## 5. Quick Put-It-All-Together Example

```python
item = input("What are you buying? ")
quantity = int(input("How many? "))
unit_price = float(input("Price per item: "))

total = quantity * unit_price
print(f"You bought {quantity}x {item} for ${total:.2f}.")
```
