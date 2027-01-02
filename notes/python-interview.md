# Python Interview Notes

Core Python revision for BCA placement interviews — the concepts asked most often, with short examples you can explain out loud.

## Data types and mutability
- Immutable: `int`, `float`, `str`, `tuple`, `frozenset` — value cannot change after creation.
- Mutable: `list`, `dict`, `set` — can be changed in place.
- Interview trap: a mutable default argument (`def f(x=[]):`) is shared across calls. Use `None` and create the list inside.

## List vs tuple vs set vs dict
- List: ordered, mutable, duplicates allowed. Index access O(1), search O(n).
- Tuple: ordered, immutable — use for fixed data, and as dict keys.
- Set: unordered, unique items, membership test O(1) average.
- Dict: key-value pairs, keys unique and hashable, lookup O(1) average.

## Strings
- Strings are immutable; `s[::-1]` reverses, `s.split()` splits on whitespace, `"-".join(parts)` joins.
- f-strings: `f"Hello {name}"` — preferred over `%` formatting.

## Functions
- `*args` collects extra positional arguments into a tuple; `**kwargs` collects keyword arguments into a dict.
- Lambda: small anonymous function, e.g. `sorted(data, key=lambda x: x[1])`.
- List comprehension: `[x*x for x in range(5) if x % 2 == 0]` — readable one-line loop.

## OOP in Python
- Class vs object, `__init__` constructor, `self` refers to the current instance.
- Inheritance: `class Child(Parent):`; `super().__init__()` calls the parent constructor.
- Encapsulation is by convention: `_protected`, `__private` (name mangling).
- Polymorphism: same method name, different behaviour per class (duck typing).

## Exception handling
```python
try:
    value = int(text)
except ValueError:
    value = 0
finally:
    print("always runs")
```

## Common interview questions
1. What is the difference between `==` and `is`? (`==` compares values, `is` compares identity/memory.)
2. How does Python handle memory? (Reference counting plus a garbage collector for cycles.)
3. What is a decorator? (A function that wraps another function to add behaviour.)
4. List vs array? (List holds mixed types; `array`/NumPy holds one type, faster for numbers.)
5. What does `if __name__ == "__main__":` do? (Runs code only when the file is executed directly, not imported.)
6. Shallow copy vs deep copy? (`copy.copy` copies outer object; `copy.deepcopy` copies nested objects too.)

## Practice tasks
- Count word frequency in a sentence using a dict.
- Remove duplicates from a list while keeping order.
- Check palindrome, reverse words in a sentence, find second largest number.

## Author

**Rishab Kumar (ezrishab)** — final-year BCA student at CIMAGE Professional College, Patna, Bihar (2024–2027), building with Flutter, Java, React and Python. Open to internships and entry-level IT roles.

- GitHub: https://github.com/ezrishab
- LinkedIn: https://www.linkedin.com/in/ezrishab/
- Instagram: https://www.instagram.com/ezrishab/
- Portfolio: https://ezrishab.github.io/
- Google Developer: https://g.dev/ezrishab
