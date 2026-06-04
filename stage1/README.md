# Stage 1 — Mathematical Foundations

**Goal:** Build the mental vocabulary for analyzing algorithms.

This stage is where we shift from **writing code that works** to **understanding why it works efficiently** (or doesn't). Big-O gives us a shared language for talking about performance. Logarithm and recursion are the building blocks of nearly every non-trivial algorithm you'll encounter. Modulo shows up everywhere — hashing, circular buffers, scheduling.

---

## What You Will Learn

| Topic | Why It Matters | Exit Criterion |
|-------|----------------|----------------|
| **Big-O Notation** | The vocabulary of algorithm performance. Every interview starts here. | Given any Python/Go snippet, state its time and space complexity without hesitation |
| **Logarithm Basics** | Powers of 2, log base 2, the relationship that makes binary search O(log n) | Explain why doubling input size only adds one step to a binary search |
| **Recursion Fundamentals** | Call stack, base case, recursion trees — the foundation of divide-and-conquer | Draw the recursion tree for `fib(n)` and compute it by hand |
| **Modulo Arithmetic** | Hash functions, circular buffers, ring scheduling, partitioning | Use modulo correctly in a hash map context or circular buffer |

---

## Why These Are Prerequisites

Data structures (Stage 2) are containers — you need to know what operations *cost* before you can pick the right container. A hash map lookup is O(1), a linked list lookup is O(n). Big-O is what makes that distinction actionable.

Algorithms (Stage 3) are built on recursion and divide-and-conquer. Merge sort, quicksort, binary search, tree traversals, DFS, backtracking — all recursively defined. If recursion is fuzzy, these will be fuzzy too.

Logarithm isn't just math homework — it's the reason we can search sorted data in O(log n) instead of O(n), and the reason balanced trees stay O(log n) even with insertions.

Modulo isn't just "remainder" — it's how hash maps distribute keys, how circular buffers wrap around, how load balancers round-robin.

---

## The Mental Shift: Scripting → Analyzing

Before this stage, you probably write code like this:

```python
# Write code that works, ship it
for server in servers:
    response = requests.get(f"http://{server}/health")
    print(response.status_code)
```

After this stage, you also ask:

- What if `servers` has 10,000 entries? 1,000,000?
- Is the API call the bottleneck? Is it the loop?
- Could I batch these? Parallelize them?

This is the shift from **scripts** to **engineered solutions**. You're not just making it work — you're making it scale.

---

## How Stage 1 Connects to Stage 2 (Data Structures)

```
Stage 1: "How fast is this operation?"
Stage 2: "Which data structure makes the right operations fast?"

Example:
- Array: index lookup is O(1)  ← we can only know this is "good" with Big-O
- Hash Map: average O(1) insert/lookup  ← amortized analysis from Stage 1
- BST: O(log n) search  ← logarithm from Stage 1
- Recursive tree traversal  ← recursion from Stage 1
```

Every data structure decision in Stage 2 is backed by a complexity argument from Stage 1.

---

## What Comes Next

After completing Stage 1, you will be able to look at any code snippet and analyze its performance characteristics. You will understand why binary search is faster than linear search, why merge sort scales better than bubble sort, and why hash map lookups are considered "constant time" (with caveats).

Then Stage 2 gives you the actual data structures to work with — arrays, maps, trees, graphs — and Stage 3 gives you the algorithmic patterns that combine them into solutions.

---

## Quick Reference

- **Big-O** — Upper bound on growth rate. Worst case.
- **Logarithm** — `log₂(1024) = 10` because `2¹⁰ = 1024`
- **Recursion** — Function calls itself. Base case stops it. Watch the call stack.
- **Modulo** — `a % b` is the remainder of `a / b`. Wraps around.

---

## Status

- [ ] Big-O Notation
- [ ] Logarithm Basics
- [ ] Recursion Fundamentals
- [ ] Modulo Arithmetic