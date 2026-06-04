# Python 101.1 — Variables, Types, and Strings

**Module:** 101.1  
**Goal:** Understand Python's type system, variable model, string operations, and formatting — the building blocks for everything that follows.

**Time estimate:** 2–3 hours (with exercises)

---

## Variables: Assignment and Identity

### Basic assignment

In Python, a variable is a name绑 to an object. There's no declaration, no type annotation at the assignment level — the object carries its type.

```python
x = 42         # int
name = "Alice" # str
pi = 3.14159   # float
active = True  # bool
nothing = None # NoneType (null-like)
```

### Multiple assignment (unpacking)

Python lets you assign multiple variables in one line — essential for functions that return tuples and for swapping values cleanly.

```python
# Tuple unpacking
coordinates = (10.5, 20.3)
x, y = coordinates

# Works with lists too
first, *rest = [1, 2, 3, 4, 5]
# first = 1, rest = [2, 3, 4, 5]

# Swap without temp variable — Pythonic
a, b = b, a

# Multiple targets (all point to same object initially)
x = y = z = 0  # All three names refer to the same int object
```

**DSA relevance:** Unpacking is common in problems that return coordinate pairs, intervals, or multiple values. Swapping without a temp variable is a pattern you should have in your toolkit.

**DevOps relevance:** Configuration values often come in as grouped data — host/port pairs, metric names with values. Unpacking makes parsing clean.

```python
# Example: parsing a host:port string
endpoint = "db.prod.internal:5432"
host, port = endpoint.split(":")
port = int(port)  # CLI args, env vars — everything comes in as str
```

### Variable shadowing

A name in an inner scope can shadow a name from an outer scope. Python uses indentation to define scope.

```python
count = 10  # global

def process():
    count = 5  # shadows global — this function's local variable
    print(count)  # prints 5

process()
print(count)  # prints 10 — global unchanged
```

This matters for DSA because algorithm implementations often live inside functions, and you need to understand when you're modifying a shared structure vs. a local copy.

---

## Types: int, float, str, bool, None

### Integers

Python's `int` is arbitrary precision — it can grow as large as memory allows. No overflow like in C/Go fixed-width ints.

```python
big = 10**1000  # 1 followed by 1000 zeros — works fine
```

In DSA, this matters when analyzing overflow risks. Python's int handles big numbers, but you should still know the cost model — arithmetic on huge ints is O(n) in number of digits.

```python
# Demonstrating int operations
a = 2**60
b = 3**40
print(a + b)  # arbitrary precision, no overflow
```

### Floats

IEEE 754 double precision. For exact decimal arithmetic (e.g., currency), use `decimal.Decimal` — but for DSA, standard floats are fine.

```python
price = 19.99
ratio = 0.1
print(price * ratio)  # 1.9990000000000001 — float precision issue
# For exactness: from decimal import Decimal
```

### Booleans

`True` and `False`. In Python, booleans are subclasses of `int` — `True == 1`, `False == 0`. This is convenient but can be surprising.

```python
print(True + True)   # 2
print(True + False)  # 1
print(isinstance(True, int))  # True
```

Falsy values in Python (things that evaluate to `False` in boolean contexts):
```python
False, None, 0, 0.0, "", [], {}, set()  # all falsy
```

### None

Python's null type. Use `None` to represent absence of a value, not `null` or `NULL`. Function default arguments should often be `None` rather than `0` or `""` to distinguish "not provided" from "provided as zero/empty".

```python
def find_user(username, default=None):
    if default is not None:
        # user didn't provide a fallback, but we have a default
        pass
    return default
```

---

## Type Hints (PEP 484)

Type hints don't affect runtime behavior — they're documentation and tooling support. But they're essential for DSA readability: when you look at a function signature and immediately know the types, you spend less mental energy parsing and more on the algorithm.

### Basic annotations

```python
def sort_array(arr: list[int], descending: bool = False) -> list[int]:
    return sorted(arr, reverse=descending)

def binary_search(target: int, haystack: list[int]) -> int:
    # Returns index or -1 if not found
    pass
```

### Why type hints help DSA readability

When you're working through an algorithm, the types tell you:
- Is `arr` modified in place or is a new list returned?
- Is `target` an int, a string, or something else?
- Does the function return the found value or an index?

```python
# Without hints — what's the return type? What's expected?
def search(candidates, criteria):
    ...
```

```python
# With hints — immediate clarity
def search(candidates: list[int], criteria: int) -> int | None:
    # Returns index of found item or None
    ...
```

### Module-level type hints

For more complex type expressions, import from `typing`:

```python
from typing import Optional

def find_index(items: list[str], target: str) -> Optional[int]:
    """Return index of target in items, or None if not found."""
    try:
        return items.index(target)
    except ValueError:
        return None
```

Type hints are used extensively in later modules — get comfortable writing them.

---

## String Formatting

Python has four ways to format strings. Know all four — you'll encounter all of them in codebases.

### f-strings (Python 3.6+)

The modern standard. Expressions inside `{}` are evaluated at runtime.

```python
name = "Alice"
age = 30
height_cm = 167.5

print(f"{name} is {age} years old and {height_cm:.1f} cm tall")
# Alice is 30 years old and 167.5 cm tall
```

```python
# Expressions inside f-strings
items = ["apple", "banana", "cherry"]
print(f"First: {items[0]}, Count: {len(items)}")
# First: apple, Count: 3

# Format specifiers
import math
print(f"Pi to 4 decimals: {math.pi:.4f}")  # 3.1416
print(f"Binary: {42:b}, Hex: {42:x}")       # Binary: 101010, Hex: 2a
```

### .format() method

Older style, still widely used. Uses `{}` as placeholders.

```python
template = "{} is {} years old"
print(template.format("Alice", 30))

# With positional arguments
print("{0} is {1}, {0} likes {2}".format("Bob", 25, "pizza"))
# Bob is 25, Bob likes pizza

# With named arguments
print("{name} scored {score:.1f}".format(name="Carol", score=95.7))
# Carol scored 95.7
```

### % formatting (old style, C-like)

Works like C's printf — less common in new code, but you'll see it in older codebases.

```python
name = "Dave"
score = 87
print("%s scored %d points" % (name, score))
# Dave scored 87 points

# Format specifiers
print("Pi is %.2f" % math.pi)  # 3.14
print("Hex: %x" % 255)          # ff
```

### String concatenation

```python
# Direct concatenation — avoids in performance-critical paths
first = "Hello"
second = "World"
result = first + ", " + second  # "Hello, World"

# join() for multiple parts — more efficient than + in loops
parts = ["log", "entry", "42"]
line = " ".join(parts)  # "log entry 42"

# Repetition
line = "-" * 40  # "----------------------------------------"
```

---

## String Slicing and Immutability

### Slicing

Python strings support slicing with `[start:stop:step]`. The stop index is exclusive.

```python
text = "Hello, World!"

print(text[0])       # H — single character
print(text[0:5])     # Hello — positions 0 to 4
print(text[7:12])    # World — positions 7 to 11
print(text[::-1])    # !dlroW ,olleH — reversed
print(text[:5])      # Hello — from start
print(text[7:])      # World! — to end
print(text[-6:-1])   # World — negative indices count from end
```

### Immutability

**Strings in Python are immutable.** This is a fundamental property with major DSA implications.

What this means:
```python
s = "hello"
# s[0] = "H"  # TypeError: 'str' object does not support item assignment

# You must create a new string
s = "H" + s[1:]  # "Hello" — new string, old one is garbage-collected
```

Why this matters for cost models:
```python
# In-place modification: O(1)
# Creating new string: O(n) where n is string length

# Naive string building in a loop — O(n^2) total!
result = ""
for i in range(100):
    result = result + str(i)  # Each + creates a new string

# Better: O(n) total
parts = []
for i in range(100):
    parts.append(str(i))
result = "".join(parts)  # Single O(n) join at the end
```

**DSA relevance:** In array problems, you often need to "modify" a string. Since you can't modify in place, you create a new string or use a list of characters (which IS mutable). This is why many string algorithms use `list(s)` to get a mutable character array, then `''.join()` at the end.

```python
# String to mutable character array
chars = list("hello")  # ['h', 'e', 'l', 'l', 'o']
chars[0] = "H"         # Works — list is mutable
result = "".join(chars)  # "Hello"
```

### ord() and chr()

```python
# ord() — character to integer (ASCII/Unicode code point)
print(ord('A'))  # 65
print(ord('a'))  # 97
print(ord('0'))  # 48

# chr() — integer to character
print(chr(65))   # 'A'
print(chr(97))   # 'a'
print(chr(48))   # '0'
```

These are useful for problems involving character arithmetic or encoding.

```python
# Caesar cipher — shift characters by a number
def caesar_encrypt(text: str, shift: int) -> str:
    result = []
    for ch in text:
        if ch.isalpha():
            base = ord('A') if ch.isupper() else ord('a')
            result.append(chr(base + (ord(ch) - base + shift) % 26))
        else:
            result.append(ch)
    return "".join(result)

print(caesar_encrypt("Hello, World!", 3))  # Khoor, Zruog!
```

---

## bytes vs str

In Python 3, `str` and `bytes` are distinct types. `str` is Unicode text, `bytes` is raw binary data.

```python
text = "café"           # str — Unicode
data = b"café"          # bytes — ASCII only (é causes error in source)
data = "café".encode()  # bytes: b'caf\xc3\xa9'

# Decode bytes to str
decoded = data.decode()  # "café"

# UTF-8 encoding
utf8_bytes = "hello".encode("utf-8")  # b'hello'
print(utf8_bytes)  # b'hello'
```

**DevOps relevance:** Network data, file I/O in binary mode, API responses, and encoding issues all involve `bytes`. Environment variables are always `str`, but when you read a secret from a vault or parse binary config, you'll encounter `bytes`.

```python
# Reading a binary file
with open("image.png", "rb") as f:
    data = f.read()  # bytes

# Env vars — always str, needs conversion
port_str = os.getenv("PORT", "8080")  # str
port = int(port_str)  # convert to int
```

---

## DevOps Angle: Strings in Practice

### Environment variables are always strings

```python
import os

# Everything from env is a string — you decide the type
timeout_str = os.getenv("TIMEOUT", "30")  # default as str
timeout = int(timeout_str)  # parse to int

enabled_str = os.getenv("ENABLED", "false")  # "true" or "false"
enabled = enabled_str.lower() == "true"  # parse to bool

listening_port = int(os.getenv("PORT", "8080"))  # common pattern
```

### Type coercion from CLI args

```python
import sys

# sys.argv[0] is the script name, [1:] are args
args = sys.argv[1:]

for arg in args:
    # All args are strings — convert as needed
    try:
        value = int(arg)  # numeric argument
    except ValueError:
        value = arg       # string argument
    print(f"Got: {value}")
```

### f-strings for log formatting

```python
import time

def log(level: str, message: str, count: int = 0):
    timestamp = time.strftime("%Y-%m-%d %H:%M:%S")
    print(f"[{timestamp}] {level.upper():<8} {message} | count={count}")

log("info", "Service started", 0)
log("error", "Connection failed", 42)
log("warn", "Retrying", 3)
```

### YAML/JSON values as strings that need parsing

```python
import json

# Config loaded from file/API — all values start as str or basic types
config_json = '{"port": 8080, "debug": true, "hosts": ["a", "b"]}'
config = json.loads(config_json)

# config['port'] is already int (JSON parse handles it)
# If loading from YAML, all values might be str and need conversion

# Pattern: env var string that needs parsing
env_config = os.getenv("SERVICE_CONFIG", '{"timeout": 30}')
cfg = json.loads(env_config)
timeout = cfg.get("timeout", 30)
```

---

## Exercises

### Exercise 1: Format a variable 5 ways

Take the following variables and print the sentence using each of these methods:
- f-string
- `.format()` method
- `%` formatting (old style)
- string concatenation (`+`)
- `join()` (make it work for this sentence)

```python
name = "Alice"
score = 95
total = 100
# Goal: "Alice scored 95 out of 100 points"
```

Each method produces the same output, but demonstrates different approaches.

---

### Exercise 2: Slice a path string to get filename and extension

Given a file path, extract the filename (without extension) and the extension separately.

```python
path = "/var/log/nginx/access.log"

# Your code here
# filename should be "access"
# extension should be "log"
```

Hint: Use `os.path.basename()` and `os.path.splitext()` — or do it manually with `rfind()` and slicing.

Then write a function that handles paths without extensions too (like `/home/user/README`).

---

### Exercise 3: Use type hints on a function

Write a function that finds the most frequent element in a list. Use type hints. Explain why the type hints help when you're reading the code later (imagine looking at this in a DSA problem context without knowing what it does).

```python
from collections import Counter

def most_frequent(items: list[int]) -> int | None:
    """Return the most common element, or None if list is empty."""
    if not items:
        return None
    count = Counter(items)
    return count.most_common(1)[0][0]

# Explain: what does this function take? What does it return?
# What would change if you removed the type hints?
```

Extend it to return the count too, using a `tuple[int, int]` return type.

---

### Exercise 4: ord/chr character conversion

Write a function that takes a string and returns a new string where each character is shifted by `n` positions in the alphabet (Caesar cipher). Use `ord()` and `chr()`.

```python
def caesar(text: str, n: int) -> str:
    # Your implementation
    pass

# Test:
print(caesar("abc", 1))  # bcd
print(caesar("xyz", 3))  # abc
print(caesar("Hello, World!", 5))  # Mjqqt, Btwqi!
```

Then modify it to handle both uppercase and lowercase letters while leaving non-alphabetic characters (spaces, punctuation) unchanged.

---

## Key Takeaways

1. **Variables are names bound to objects** — no declaration, no fixed type. Multiple assignment and unpacking are powerful patterns.

2. **Strings are immutable** — any "modification" creates a new string. For O(n) string building in loops, use a list and `join()`.

3. **Type hints don't affect runtime** but dramatically improve readability for DSA — state your contract clearly.

4. **ord/chr** bridge between characters and integers — useful for encoding problems and character arithmetic.

5. **DevOps context**: env vars are strings needing type coercion, f-strings are the standard for log formatting, bytes and str are distinct types handling different data.

---

## Next step

Continue to [python101.2 — Control Flow](./python101.2-control-flow.md) — if/elif/else, for, while, match statements, and when to use which.