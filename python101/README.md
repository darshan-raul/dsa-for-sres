# Python 101 — Foundations

**Module stage:** Stage 0A  
**Goal:** Build solid Python foundations — not just scripts, but the structured thinking needed for DSA.

---

## What is this?

Python 101 is the first module of the DSA Prep curriculum. It covers Python fundamentals that you'll use in every subsequent module — not as academic theory, but as practical tools.

You write Python scripts already. This module bridges that knowledge to DSA-level thinking: understanding cost models, writing structured algorithms, and using Python's type system to make code readable and debuggable.

If you're comfortable with Python basics, work through these quickly. If you're rusty, take your time — every concept here gets used repeatedly in later stages.

---

## How does it fit into the curriculum?

```
Stage 0 — Foundations
├── 0A — Python 101       ← You are here
└── 0B — Go 101

Stage 1 — Mathematical Foundations (Big-O, recursion)
Stage 2 — Core Data Structures (arrays, hash maps, trees, graphs)
Stage 3 — Algorithmic Patterns (sorting, DP, greedy, BFS/DFS)
Stage 4 — Problem Solving Under Pressure (timed mocks)
Stage 5 — Advanced Topics (Dijkstra, segment trees)
```

Python 101 is the foundation. Stage 1+ uses Python to implement and analyze algorithms. If you don't have the Python fundamentals solid, later stages will feel like swimming upstream.

---

## Prerequisites

- Basic programming knowledge: variables, loops, functions — even from another language
- Comfortable in a terminal (you'll run Python code yourself)
- Python 3.10+ installed (`python3 --version`)
- No prior DSA knowledge needed — that's what the curriculum builds

---

## How to use these docs

### Work through sequentially

Each module builds on the previous. The exercises at the end of each file are cumulative — later exercises assume you've internalized earlier concepts.

```
python101.1 → python101.2 → ... → python101.8
```

Don't skip. If "variables and types" feels trivial, do the exercises anyway — they're designed to cement the mental models you'll need later.

### Every module ends with exercises

The exercises are the curriculum. Read the explanation, then actually write and run the code. DSA is a skill, not a knowledge base — you learn by doing.

If an exercise takes you 20 minutes, that's normal. If it takes you 2 hours, don't panic — struggle is the learning. If it takes you 5 minutes, try the stretch goals.

### Run the code yourself

Every code block in these docs is runnable. Copy it, run it, break it, modify it. Python's REPL (`python3`) is your sandbox.

```bash
# Quick test of any snippet
python3 -c "print('hello')"
```

---

## Why Python for DSA?

You might ask: Go is more explicit, more rigorous, closer to how computers actually work. Why start with Python?

### Speed of prototyping

```python
# Python: express an idea in 30 seconds
def has_pair_with_sum(nums, target):
    seen = set()
    for n in nums:
        if target - n in seen:
            return True
        seen.add(n)
    return False
```

The same logic in Go takes 3x the code for no algorithmic benefit during learning. When you're internalizing patterns, Python's brevity lets you focus on the idea, not the syntax.

### List comprehensions

One line to filter, transform, and combine — essential for clean algorithm code.

```python
# All squares of even numbers up to 20
squares = [x**2 for x in range(21) if x % 2 == 0]
# [0, 4, 16, 36, 64, 100, 144, 196, 256, 324, 400]
```

### Dict as a hash map

`dict` in Python is a production-quality hash map with O(1) average-case insert and lookup. This is your building block for caching, memoization, frequency counting, and more — all built into the standard library.

```python
# Frequency counting — O(n)
from collections import Counter
word_counts = Counter("abracadabra")
# Counter({'a': 5, 'b': 2, 'r': 2, 'c': 1, 'd': 1})
```

### The DevOps angle

You already work with these concepts daily:

- **YAML/JSON parsing** — Python's `dict` and `list` are natural targets for parsed config files
- **Environment variables** — always strings, needing type coercion (more in 101.1)
- **Log formatting** — f-strings for structured output (more in 101.1)
- **API responses** — JSON as `dict`/list, not as typed structs

Python makes it natural to work with the same data structures DSA uses — arrays, hash maps, sets — without forcing you into a rigid type system before you understand the concepts.

Go comes in Stage 0B to reinforce understanding through a different mental model: explicit error handling, value semantics, and no garbage collection overhead. You'll see the same algorithms expressed in both languages, which is the point — the algorithm is the thing being learned.

---

## Module roadmap

| Module | Topics |
|--------|--------|
| 101.1 | Variables, types, strings, f-strings, formatting |
| 101.2 | Control flow — if/elif/else, for, while, match |
| 101.3 | Functions — args, kwargs, return, closures, decorators |
| 101.4 | Data structures — list, dict, set, tuple, collections |
| 101.5 | OOP — classes, inheritance, dunder methods, dataclasses |
| 101.6 | File I/O, context managers, exceptions |
| 101.7 | Iterators, generators, list comprehensions, generator expressions |
| 101.8 | Type hints, testing with pytest, virtual environments |

---

## Getting help

If a concept is unclear:
1. Run the code examples yourself, change them, see what happens
2. Read the exercise solutions (they have more context)
3. Check Python's built-in `help()` — `help(str.upper)` works
4. Move on and return later — sometimes concepts click after seeing them in context

---

## Next step

Start with [python101.1 — Variables, Types, and Strings](./python101.1-variables-types.md)