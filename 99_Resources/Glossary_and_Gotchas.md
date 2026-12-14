# Glossary & Common Beginner Gotchas

A quick-reference sheet of the most important mental models and common traps from our study sessions.

---

## Key Mental Models

### Mutable vs. Immutable
* **Mutable** *(changeable in place)*: `list`, `dict`, `set`  
  → Like a **whiteboard**: you can add, remove, or edit items directly (`my_list.append(4)`).
* **Immutable** *(unchangeable)*: `int`, `float`, `str`, `bool`, `tuple`, `None`  
  → Like a **printed receipt**: you can't alter it in place. Reassigning `x = x + 1` points `x` to a brand-new value.

### `if __name__ == "__main__":`
* Python automatically gives every file a hidden nametag `__name__`.
* If you **run** the file directly, `__name__` is `"__main__"`.
* If another file **imports** it, `__name__` is the filename (e.g., `"greetings"`).
* Wrapping startup code in `if __name__ == "__main__":` prevents a file from auto-running when another file imports its functions. *(Not needed for tiny single-file exercises, but standard in multi-file projects!)*

---

## Top 5 Beginner Gotchas

1. **`input()` ALWAYS returns a `str` (text):**  
   Even if the user types `25`, `input()` gives `"25"`. Wrap it in `int(...)` or `float(...)` before doing math.
2. **`=` vs `==`:**  
   `x = 5` *stores* `5` in `x`. `x == 5` *checks* if `x` equals `5` (`True`/`False`).
3. **Division `/` always returns a `float`:**  
   `10 / 2` evaluates to `5.0` (`float`). Use `//` (`10 // 2` → `5`) for whole-number floor division.
4. **`int("3.14")` causes a `ValueError`:**  
   `int()` can't parse a decimal string directly—convert with `float("3.14")` first, then `int(...)` if needed.
5. **Indentation matters:**  
   Python uses **4 spaces** (not `{}`) to group code inside `if`, `for`, `def`, and `class`. Mixing spaces and tabs causes `IndentationError`.
