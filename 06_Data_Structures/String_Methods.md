# Python String Methods – Cheatsheet

> [← Back to Python Home](../00_MOC_Python_Home.md) · Related: [Data Types](../02_Basic_Syntax/Data_Types.md) · [Input and Output](../02_Basic_Syntax/Input_and_Output.md)

Strings (`str`) are ordered sequences of characters. Because strings are **immutable**, string methods **never change the original string**—they always return a **new** string (or another value like a `list` or `int`).

---

## 1. Built-in `len()`, Indexing & Membership

| Tool | Meaning | Description | Example (`s = "Python"`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `len(s)` | Length | Built-in function that counts all characters (including spaces & punctuation) | `len("Hi there!")` | `9` |
| `s[i]` | Index | Gets the single character at position `i` (starts at `0`; `-1` is last) | `s[0]`, `s[-1]` | `'P'`, `'n'` |
| `s[a:b]` | Slice | Extracts characters from index `a` up to (not including) `b` | `s[0:2]` | `'Py'` |
| `in` | Contains | Checks if a substring exists inside the string (`True`/`False`) | `"th" in s` | `True` |

---

## 2. Changing Case

| Method | Meaning | Description | Example (`s = "hello world"`) | Result |
| :--- | :--- | :--- | :--- | :--- |
| `str.lower()` | Lowercase | Converts every letter to lowercase (great for comparing user input) | `s.lower()` | `"hello world"` |
| `str.upper()` | Uppercase | Converts every letter to UPPERCASE | `s.upper()` | `"HELLO WORLD"` |
| `str.title()` | Title Case | Capitalizes the first letter of **every word** | `s.title()` | `"Hello World"` |
| `str.capitalize()` | Sentence case | Capitalizes only the **first character** of the string; lowercases the rest | `s.capitalize()` | `"Hello world"` |

---

## 3. Cleaning & Replacing Text

| Method | Meaning | Description | Example | Result |
| :--- | :--- | :--- | :--- | :--- |
| `str.strip()` | Trim edges | Removes whitespace (spaces, `\n`, `\t`) from both ends (or `lstrip`/`rstrip` for one side) | `"  hi  ".strip()` | `"hi"` |
| `str.replace(old, new)` | Find & replace | Returns a new string with all occurrences of `old` replaced by `new` | `"cat".replace("c", "b")` | `"bat"` |

---

## 4. Splitting & Joining

| Method | Meaning | Description | Example | Result |
| :--- | :--- | :--- | :--- | :--- |
| `str.split(sep)` | String → List | Splits a string into a `list` of pieces (default splits on any whitespace) | `"a,b,c".split(",")` | `['a', 'b', 'c']` |
| `sep.join(list)` | List → String | Joins a `list` of strings into one string using `sep` between items | `"-".join(['a', 'b'])` | `"a-b"` |

```python
sentence = "Python is fun"
words = sentence.split()      # ['Python', 'is', 'fun']
rejoined = " ".join(words)    # "Python is fun"
```

---

## 5. Searching & Checking Content

| Method | Meaning | Description | Example | Result |
| :--- | :--- | :--- | :--- | :--- |
| `str.find(sub)` | Find index | Returns the first index where `sub` appears, or `-1` if not found | `"banana".find("na")` | `2` |
| `str.count(sub)` | Count matches | Counts how many times `sub` appears in the string | `"banana".count("a")` | `3` |
| `str.startswith(pre)` | Prefix check | Returns `True` if the string starts with `pre` | `"hello.py".startswith("he")` | `True` |
| `str.endswith(suf)` | Suffix check | Returns `True` if the string ends with `suf` | `"hello.py".endswith(".py")` | `True` |
| `str.isdigit()` | Digits only? | Returns `True` if all characters are digits (`0–9`) and string isn't empty | `"123".isdigit()` | `True` |
| `str.isalpha()` | Letters only? | Returns `True` if all characters are letters (`a–z`, `A–Z`) | `"Ada".isalpha()` | `True` |

---

## Handy Notes & Common Gotchas
* **Save the result!** Writing `name.upper()` by itself throws away the result because strings are immutable. Always assign it: `name = name.upper()`.
* **`len()` is a function, not a method:** Write `len(my_str)`, **not** `my_str.len()`.
* **`.join()` only works on strings:** Every item in the list passed to `",".join(items)` must be a `str` (if there are numbers, convert them with `str()` first).
