# Python 101.4 — Data Structures

**Module:** Python 101.4  
**Goal:** Master Python's built-in data structures with explicit cost models.  
**Prerequisites:** Python 101.1–101.3 (variables, control flow, functions).

---

## Why This Matters for DSA

Every data structure in this module maps directly to a DSA concept you will implement:

| Python Structure | DSA Concept | Why It Matters |
|------------------|-------------|----------------|
| `list` | Dynamic array / Stack / Queue | O(1) append, O(n) insert at front |
| `dict` | Hash map | O(1) average lookup/insert/delete |
| `set` | Hash set | O(1) membership testing |
| `collections.deque` | Linked list (doubly) | O(1) insert/delete at both ends |
| `tuple` | Immutable sequence | Hashable = can be dict key |

DevOps already uses all of these — now you understand the cost model.

---

## 1. `list` — Dynamic Array

Python's `list` is a dynamic array (not a linked list). Understanding this distinction is critical for predicting performance.

### Memory Layout

```
Index:    [0]    [1]    [2]    [3]    [4]
Value:    "a"   "b"   "c"   "d"   "e"
Memory:  0x100  0x108  0x110  0x118  0x120
```

Elements are stored in contiguous memory. This enables O(1) random access but makes insertions expensive when they require shifting.

### Cost Model — Know These Cold

| Operation | Complexity | Why |
|-----------|------------|-----|
| `lst.append(x)` | **O(1) amortized** | Usually no resize. Resize copies all elements — but that cost spreads across N appends. |
| `lst.pop()` | **O(1)** | Remove from end, no shifting |
| `lst.insert(0, x)` | **O(n)** | Must shift every element rightward |
| `lst.pop(0)` | **O(n)** | Must shift every element leftward |
| `lst[i]` (read) | **O(1)** | Contiguous memory — direct calculation |
| `lst[i]` (write) | **O(1)** | Same as read |
| `lst.insert(i, x)` | **O(n)** | Shift elements at i and beyond rightward |
| `lst.remove(x)` | **O(n)** | Must find element, then shift leftward |
| `x in lst` | **O(n)** | Linear scan |
| `lst[:k]` (slice) | **O(k)** | Copies k elements |

### Amortized vs Worst-Case — Why `append` is O(1) Amortized

When a list runs out of space, it allocates a new, larger array and copies all elements over. The resize factor is typically 1.125× or 1.5× (implementation-dependent).

```
Initial capacity: 4
After 4 appends: capacity = 4
5th append: allocate capacity=6, copy 4 elements → O(n) copy
After 6 appends: capacity = 6
7th append: allocate capacity=8, copy 6 elements → O(n) copy
```

The key insight: each element gets copied at most a constant number of times across the list's lifetime. So the total cost of N appends is O(N), making amortized cost O(1).

**But the worst-case single append is O(n)** if a resize is triggered.

```python
import time

# Demonstrate amortized O(1) vs O(n) worst case
def benchmark_append():
    import time
    sizes = [10_000, 100_000, 1_000_000]
    for n in sizes:
        lst = []
        start = time.perf_counter()
        for _ in range(n):
            lst.append(0)
        elapsed = time.perf_counter() - start
        print(f"append {n:,} elements: {elapsed:.4f}s ({n/elapsed:,.0f} ops/sec)")

def benchmark_insert_front():
    """list.insert(0, x) is O(n) — this shows the dramatic difference."""
    import time
    sizes = [1_000, 2_000, 4_000, 8_000]
    for n in sizes:
        lst = []
        start = time.perf_counter()
        for i in range(n):
            lst.insert(0, i)  # O(n) every time!
        elapsed = time.perf_counter() - start
        print(f"insert(0) {n:,} times: {elapsed:.4f}s ({n/elapsed:,.0f} ops/sec)")

print("=== append (amortized O(1)) ===")
benchmark_append()
print("\n=== insert(0) (O(n) each) ===")
benchmark_insert_front()
```

Expected output (you'll see insert(0) scale quadratically while append stays linear):

```
=== append (amortized O(1)) ===
append 10,000 elements: 0.0008s (12,500,000 ops/sec)
append 100,000 elements: 0.0079s (12,700,000 ops/sec)
append 1,000,000 elements: 0.0821s (12,200,000 ops/sec)

=== insert(0) (O(n) each) ===
insert(0) 1,000 times: 0.0001s (9,700,000 ops/sec)
insert(0) 2,000 times: 0.0004s (5,300,000 ops/sec)
insert(0) 4,000 times: 0.0017s (2,400,000 ops/sec)
insert(0) 8,000 times: 0.0068s (1,200,000 ops/sec)
```

The append throughput stays constant; insert(0) degrades as N grows because each insert shifts O(n) elements.

### List Comprehensions

```python
# Basic syntax: [expression for item in iterable]
squares = [x**2 for x in range(10)]  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# With condition: [expr for item in iterable if condition]
evens = [x for x in range(20) if x % 2 == 0]  # [0, 2, 4, ..., 18]

# Nested: [expr for x in outer for y in inner]
pairs = [(x, y) for x in [1, 2] for y in ['a', 'b']]
# [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]

# Cost: O(k) where k = output length. Creating the output list takes k steps.
```

### Slicing — O(k) Where k is Slice Size

```python
lst = list(range(100))
mid = lst[10:20]       # O(10) — copies 10 elements
end = lst[90:]         # O(10) — copies last 10 elements
copy = lst[:]          # O(n) — copies entire list (full shallow copy)
step = lst[::2]        # O(n/2) — every 2nd element
reversed(lst)          # O(n) — creates new list
```

Slicing always creates a new list. `lst[:]` is not free — it copies all N elements.

### When to Use `list`

- **Use when:** Append-heavy, random access by index, stack/queue implementations
- **Avoid when:** You need O(1) insert/delete at the front — use `deque` instead
- **DevOps use case:** Log buffer (append-heavy), task queue (append + pop)

---

## 2. `dict` — Hash Map

Python's `dict` is a hash map. Every operation averages O(1), with worst-case O(n) due to hash collisions (handled via chaining or open addressing).

### Memory Layout

```
dict["cpu"] = 85
dict["mem"] = 62
dict["disk"] = 40

Hash table (array of "buckets"):
Index  Bucket
  0    None
  1    ("cpu", 85) → next
  2    None
  3    ("mem", 62) → next
  ...
  k    ("disk", 40)
```

Hash function maps "cpu" → bucket index → store value. Lookup: hash("cpu") → index → compare key → return value.

### Cost Model — Know These Cold

| Operation | Complexity | Why |
|-----------|------------|-----|
| `d[key]` (read) | **O(1) average** | Hash → index → compare key |
| `d[key] = val` (write) | **O(1) average** | Same as read |
| `key in d` | **O(1) average** | Same hash lookup |
| `d.pop(key)` | **O(1) average** | Hash → index → remove |
| `d.get(key, default)` | **O(1) average** | Same as read |
| `list(d.keys())` | **O(n)** | Must traverse all n entries |
| `list(d.values())` | **O(n)** | Must traverse all n entries |
| `list(d.items())` | **O(n)** | Must traverse all n entries |
| `del d[key]` | **O(1) average** | Hash → index → remove |

### Python 3.7+ Insertion Order Guarantee

Starting with Python 3.7, `dict` **guarantees insertion order** (迭代顺序). This is a language specification guarantee, not just an implementation detail.

```python
d = {}
d["zebra"] = 1
d["apple"] = 2
d["mango"] = 3

print(list(d.keys()))  # ['zebra', 'apple', 'mango'] — guaranteed order
```

This replaced the old CPython implementation detail from 3.6 (which guaranteed order but wasn't Language-level). For DSA, this means you can use `dict` as an ordered structure, but remember: order is insertion order, not sorted order.

### `setdefault` — Read or Create

```python
# setdefault(key, default) — returns d[key] if exists, else sets d[key]=default and returns default

# Without setdefault — verbose
if "web" not in servers:
    servers["web"] = []
servers["web"].append("web-01")

# With setdefault — concise
servers.setdefault("web", []).append("web-01")
```

This is a common pattern: "get the list for this key, creating it if empty." The alternative is `defaultdict` (see below).

### When to Use `dict`

- **Use when:** O(1) lookup by key, counting, caching, grouping
- **Avoid when:** You need sorted keys — use `sortedcontainers.SortedDict` or manually sort
- **DevOps use case:** Configuration store, environment variables, metrics by tag

---

## 3. `set` — Hash Set

A set stores unique elements. No duplicates, O(1) membership testing.

### Cost Model — Know These Cold

| Operation | Complexity | Why |
|-----------|------------|-----|
| `x in s` | **O(1) average** | Hash → probe |
| `s.add(x)` | **O(1) average** | Hash → probe, only add if not present |
| `s.remove(x)` | **O(1) average** | Hash → probe, then remove |
| `s1.union(s2)` | **O(len(s1) + len(s2))** | Must visit all elements |
| `s1.intersection(s2)` | **O(min(len(s1), len(s2)))** | Only elements in both |
| `s1.difference(s2)` | **O(len(s1))** | Elements in s1 not in s2 |
| `s1.issubset(s2)` | **O(len(s1))** | Check each element of s1 in s2 |
| `len(s)` | **O(1)** | Stored count |
| `list(s)` | **O(n)** | Enumerate all n elements |

### Set Operations

```python
regions_us = {"us-east-1", "us-west-2", "eu-west-1"}
regions_eu = {"eu-west-1", "eu-central-1"}

# Union — all elements from both
all_regions = regions_us | regions_eu         # {"us-east-1", "us-west-2", "eu-west-1", "eu-central-1"}
all_regions = regions_us.union(regions_eu)     # Equivalent method form

# Intersection — elements in both
shared = regions_us & regions_eu                # {"eu-west-1"}

# Difference — elements in left but not right
only_us = regions_us - regions_eu              # {"us-east-1", "us-west-2"}

# Symmetric difference — elements in either but not both
diff = regions_us ^ regions_eu                 # {"us-east-1", "us-west-2", "eu-central-1"}

# Subset / superset tests
{"a", "b"}.issubset({"a", "b", "c"})          # True
{"a", "b", "c"}.issuperset({"a", "b"})         # True
```

### When to Use `set`

- **Use when:** Tracking unique items, deduplication, intersection/difference logic
- **Avoid when:** You need key-value pairs — use `dict`
- **DevOps use case:** Unique error messages, distinct regions, unique IP addresses in access logs

---

## 4. `tuple` — Immutable Sequence

Tuples are immutable lists. Once created, cannot be modified. This immutability makes them **hashable**.

### Immutability

```python
t = (1, 2, "hello")
# t[0] = 99    # TypeError: 'tuple' object does not support item assignment
# t.append(3)  # AttributeError: 'tuple' has no method 'append'
# del t[0]     # TypeError: 'tuple' object does not support item deletion

# You CAN create a new tuple from an existing one
t2 = t + (3, 4)  # (1, 2, "hello", 3, 4)
```

### Why Tuple is Hashable (and List is Not)

**Hashable** means an object has a hash value that does not change during its lifetime and can be compared for equality with other hashable objects.

For an object to be hashable:
1. It must be immutable (so the hash value won't change)
2. It must implement `__hash__()` and `__eq__()`

Lists are mutable — their contents can change, which would change their hash. A list used as a dictionary key could become unhashed after insertion, breaking the hash table invariant. Therefore, lists are **not hashable**.

```python
# List — not hashable
[1, 2, 3]  # TypeError: unhashable type 'list'

# Tuple — hashable (all elements are hashable)
(1, 2, 3)  # hash = 1234567890123... (a stable integer)

# Tuple with mutable element — not hashable
([1, 2], 3)  # TypeError: unhashable type 'list'

# Hashable tuple as dict key — THIS IS THE POINT
location_data = {
    ("us-east-1", "vpc-a1b2c3"): {"az": "us-east-1a", "instance_type": "t3.medium"},
    ("eu-west-1", "vpc-d4e5f6"): {"az": "eu-west-1b", "instance_type": "t3.large"},
}
print(location_data[("us-east-1", "vpc-a1b2c3")])  # {'az': 'us-east-1a', 'instance_type': 't3.medium'}
```

### Tuple as Composite Key

```python
# Typical composite key pattern — this is huge in DevOps
services = {
    ("nginx", "prod"): {"replicas": 3, "cpu_limit": "500m"},
    ("nginx", "staging"): {"replicas": 1, "cpu_limit": "250m"},
    ("redis", "prod"): {"replicas": 2, "cpu_limit": "1Gi"},
}

# Can't do this with a list as key
# bad_key = ["nginx", "prod"]  # TypeError: unhashable type 'list'

# Tuple is perfect for (service_name, environment) composite keys
```

### Cost Model

| Operation | Complexity | Why |
|-----------|------------|-----|
| `t[i]` (read) | **O(1)** | Contiguous memory, like list |
| `t[i] = x` (write) | **N/A** | Immutable — cannot modify |
| `t + t2` | **O(len(t) + len(t2))** | Create new tuple, copy all elements |
| `t.count(x)` | **O(n)** | Linear scan |
| `t.index(x)` | **O(n)** | Linear scan |
| `x in t` | **O(n)** | Linear scan (no hash for tuple) |
| `hash(t)` | **O(n)** | Must hash all n elements |

### Named Tuples

```python
from collections import namedtuple

# Lightweight object — great for representing records
Server = namedtuple("Server", ["name", "region", "status", "cpu"])

web01 = Server("web-01", "us-east-1", "running", 45.2)
print(web01.name)      # web-01
print(web01.region)    # us-east-1
print(web01[1])        # us-east-1 — still indexable

# Named tuples are immutable (like tuple) and hashable
# Server("web-01", "us-east-1", "running", 45.2) hashable
servers = {web01}  # Works! Set of hashable named tuples
```

### When to Use `tuple`

- **Use when:** Composite keys, fixed sequences, return multiple values from a function
- **Avoid when:** You need to modify after creation
- **DevOps use case:** (region, vpc_id) composite keys, immutable server configs, return (status, message) from functions

---

## 5. `collections.Counter` — Frequency Counter

Counter is a dict subclass for counting hashable objects. It's the fastest way to count things.

### Basic Usage

```python
from collections import Counter

log_levels = ["ERROR", "INFO", "INFO", "WARNING", "ERROR", "INFO", "ERROR", "WARNING"]

# Count frequencies
counts = Counter(log_levels)
print(counts)
# Counter({'INFO': 3, 'ERROR': 3, 'WARNING': 2})

# Access count
print(counts["ERROR"])     # 3
print(counts["DEBUG"])     # 0 — no KeyError, returns 0

# Most common — returns list of (element, count) tuples
print(counts.most_common(2))
# [('INFO', 3), ('ERROR', 3)] — top 2

# All elements (sorted by count descending)
print(counts.most_common())
# [('INFO', 3), ('ERROR', 3), ('WARNING', 2)]
```

### `elements()` — Expand Counts Back to Items

```python
# elements() yields each count as a separate element
c = Counter({'a': 4, 'b': 2, 'c': 1})
print(list(c.elements()))
# ['a', 'a', 'a', 'a', 'b', 'b', 'c']
# Note: order not guaranteed (elements are unsorted)
```

### Counter Operations

```python
# Add counters
c1 = Counter(["ERROR", "ERROR", "INFO"])
c2 = Counter(["ERROR", "WARNING", "INFO", "INFO"])
combined = c1 + c2  # Counter({'ERROR': 3, 'INFO': 3, 'WARNING': 1})

# Subtract counters
c1.subtract(c2)  # In-place subtraction

# Intersection — min of counts
c1 & c2  # Counter({'ERROR': 1, 'INFO': 1})
```

### When to Use Counter

- **Use when:** Counting frequency of anything (log levels, words, IP addresses)
- **DevOps use case:** Log level frequency, request method counts, HTTP status codes, unique IPs per endpoint

---

## 6. `collections.defaultdict` — Dict That Auto-Initializes

`defaultdict` creates missing keys automatically using a `default_factory`. This eliminates the "check if key exists, create if not" pattern.

### Basic Usage

```python
from collections import defaultdict

# defaultdict(list) — missing key creates empty list []
instances_by_region = defaultdict(list)

instances_by_region["us-east-1"].append("i-0a1b2c3d")
instances_by_region["us-east-1"].append("i-4e5f6g7h")
instances_by_region["eu-west-1"].append("i-8i9j0k1l")
instances_by_region["us-east-1"].append("i-2m3n4o5p")  # Append to existing

print(dict(instances_by_region))
# {'us-east-1': ['i-0a1b2c3d', 'i-4e5f6g7h', 'i-2m3n4o5p'],
#  'eu-west-1': ['i-8i9j0k1l']}

# No KeyError — missing keys auto-created with default_factory
print(instances_by_region["ap-south-1"])  # [] — auto-created empty list
```

### Common `default_factory` Patterns

```python
from collections import defaultdict

# defaultdict(int) — for counting
word_counts = defaultdict(int)
for word in ["cpu", "mem", "disk", "cpu", "mem"]:
    word_counts[word] += 1
print(dict(word_counts))  # {'cpu': 2, 'mem': 2, 'disk': 1}

# defaultdict(set) — for unique membership
instances_by_tag = defaultdict(set)
instances_by_tag["web"].add("i-0a1b2c3d")
instances_by_tag["web"].add("i-4e5f6g7h")
instances_by_tag["database"].add("i-8i9j0k1l")
instances_by_tag["web"].add("i-0a1b2c3d")  # Already exists — set dedupes
print(dict(instances_by_tag))
# {'web': {'i-0a1b2c3d', 'i-4e5f6g7h'}, 'database': {'i-8i9j0k1l'}}

# defaultdict(lambda: defaultdict(int)) — nested defaults
nested = defaultdict(lambda: defaultdict(int))
nested["prod"]["cpu"] = 85
nested["prod"]["mem"] = 62
print(dict(nested))
# {'prod': {'cpu': 85, 'mem': 62}}
```

### `defaultdict(list)` for Aggregating Metrics

```python
from collections import defaultdict

# Group metrics by tag — this is a DevOps pattern you will use repeatedly
metrics_by_tag = defaultdict(list)
raw_metrics = [
    ("us-east-1", "cpu", 85),
    ("us-east-1", "mem", 62),
    ("eu-west-1", "cpu", 45),
    ("us-east-1", "cpu", 90),
    ("eu-west-1", "mem", 38),
]

for region, metric, value in raw_metrics:
    metrics_by_tag[region].append((metric, value))

for region, metrics in metrics_by_tag.items():
    print(f"{region}: {len(metrics)} metrics")
    for metric, value in metrics:
        print(f"  {metric}: {value}")

# Output:
# us-east-1: 3 metrics
#   cpu: 85
#   mem: 62
#   cpu: 90
# eu-west-1: 2 metrics
#   cpu: 45
#   mem: 38
```

### When to Use `defaultdict`

- **Use when:** Grouping, aggregating, building adjacency lists, counting by category
- **Avoid when:** You need to distinguish "key missing" from "key exists with empty value" (use `setdefault` or regular dict)
- **DevOps use case:** EC2 instances by region, logs by service, metrics by tag, build adjacency list for graph traversal

---

## 7. `collections.deque` — Double-Ended Queue

`deque` (pronounced "deck") is a doubly-linked list. It provides O(1) insert and delete at both ends.

### Why Not `list` for Queue Operations?

```python
# Using list as a queue — PROBLEMATIC
queue = []
queue.append("task-1")     # O(1) — good
queue.append("task-2")     # O(1) — good
queue.pop(0)              # O(n) — BAD! Must shift all elements leftward

# Using deque — CORRECT
from collections import deque
dq = deque()
dq.append("task-1")       # O(1)
dq.append("task-2")       # O(1)
dq.popleft()              # O(1) — remove from front, no shifting
```

### Cost Model — O(1) at Both Ends

| Operation | Complexity | Why |
|-----------|------------|-----|
| `dq.append(x)` | **O(1)** | Insert at right end |
| `dq.appendleft(x)` | **O(1)** | Insert at left end |
| `dq.pop()` | **O(1)** | Remove from right end |
| `dq.popleft()` | **O(1)** | Remove from left end |
| `dq[i]` | **O(1)** | Random access (but don't use deque for this) |
| `dq.insert(i, x)` | **O(n)** | Middle insertion — not optimized |
| `dq.remove(x)` | **O(n)** | Must scan and unlink |

### Basic Usage

```python
from collections import deque

dq = deque([1, 2, 3, 4, 5])
print(dq)            # deque([1, 2, 3, 4, 5])

dq.append(6)         # deque([1, 2, 3, 4, 5, 6])
dq.appendleft(0)     # deque([0, 1, 2, 3, 4, 5, 6])
dq.pop()             # 6 — returns and removes rightmost
dq.popleft()         # 0 — returns and removes leftmost

# maxlen — fixed-size deque (sliding window)
window = deque(maxlen=3)
for value in [1, 2, 3, 4, 5, 6]:
    window.append(value)
    print(window, "-> max 3, oldest dropped when full")
# deque([1], maxlen=3) -> max 3, oldest dropped when full
# deque([1, 2], maxlen=3) -> max 3, oldest dropped when full
# deque([1, 2, 3], maxlen=3) -> max 3, oldest dropped when full
# deque([2, 3, 4], maxlen=3) -> max 3, oldest dropped when full
# deque([3, 4, 5], maxlen=3) -> max 3, oldest dropped when full
# deque([4, 5, 6], maxlen=3) -> max 3, oldest dropped when full
```

### Sliding Window Over Log Lines

```python
from collections import deque

def sliding_window(lines, window_size=5):
    """Yield sliding windows of window_size lines from a log stream."""
    window = deque(maxlen=window_size)
    for line in lines:
        window.append(line)
        if len(window) == window_size:
            yield tuple(window)

# Example: Detect patterns in recent log lines
log_lines = [
    "2026-06-04 10:00:01 INFO Starting service",
    "2026-06-04 10:00:02 INFO Health check passed",
    "2026-06-04 10:00:03 WARNING High memory usage: 85%",
    "2026-06-04 10:00:04 WARNING High memory usage: 90%",
    "2026-06-04 10:00:05 ERROR OutOfMemoryError",
    "2026-06-04 10:00:06 ERROR Connection refused",
    "2026-04 10:00:07 INFO Restarting service",
]

for window in sliding_window(log_lines, window_size=3):
    if any("ERROR" in line for line in window):
        print(f"Alert window: {window}")
# Alert window: ('2026-06-04 10:00:03 WARNING High memory usage: 85%',
#                '2026-06-04 10:00:04 WARNING High memory usage: 90%',
#                '2026-06-04 10:00:05 ERROR OutOfMemoryError')
```

### When to Use `deque`

- **Use when:** Queue, BFS implementation, sliding window, append/pop at both ends
- **Avoid when:** You need random access by index — use `list` instead
- **DevOps use case:** Task queue, log sliding window, breadth-first service discovery

---

## 8. Data Structure Summary and Selection Guide

```
Need O(1) lookup by key?          → dict
Need to count things?             → Counter
Need unique elements + sets?       → set
Need composite key?                → tuple as dict key
Need O(1) append + O(1) pop end?  → list
Need O(1) append/pop both ends?    → deque
Need immutable sequence?          → tuple
Need grouping with auto-init?      → defaultdict
```

### Operation Complexity Cheat Sheet

```
                    list    dict    set     tuple   deque
-------------------------------------------------------------
Append/Add          O(1)*   O(1)*   O(1)*   O(n)**  O(1)
Pop from end        O(1)    O(1)*   N/A     N/A     O(1)
Appendleft          O(n)    N/A     N/A     N/A     O(1)
Pop from left       O(n)    N/A     N/A     N/A     O(1)
Insert at middle    O(n)    N/A     N/A     N/A     O(n)
Lookup by index     O(1)    N/A     N/A     O(1)    O(1)
Lookup by key       N/A     O(1)*   O(1)*   N/A     N/A
Slice               O(k)   N/A     N/A     O(k)    N/A
Iteration           O(n)    O(n)    O(n)    O(n)    O(n)

* = amortized  ** = creates new tuple (immutable)
```

---

## Exercises

### Exercise 1: Frequency Counter for Log Levels

**Goal:** Use `Counter` to analyze log level frequency.

```python
from collections import Counter

log_entries = [
    "2026-06-04 10:00:01 ERROR Database connection failed",
    "2026-06-04 10:00:02 INFO Health check passed",
    "2026-06-04 10:00:03 WARNING Retry attempt 1/3",
    "2026-06-04 10:00:04 ERROR Connection timeout",
    "2026-06-04 10:00:05 INFO Request processed",
    "2026-06-04 10:00:06 WARNING Retry attempt 2/3",
    "2026-06-04 10:00:07 ERROR Connection refused",
    "2026-06-04 10:00:08 INFO Cleanup complete",
    "2026-06-04 10:00:09 WARNING Retry attempt 3/3",
    "2026-06-04 10:00:10 ERROR All retries exhausted",
]

# Extract log levels
levels = [line.split()[3] for line in log_entries]
counts = Counter(levels)

print("Log Level Frequency:")
for level, count in counts.most_common():
    pct = 100 * count / len(levels)
    bar = "█" * int(pct / 2)  # Simple bar chart
    print(f"  {level:<8} {count:3d} ({pct:5.1f}%) {bar}")

# Find the most common level
most_common = counts.most_common(1)[0]
print(f"\nMost frequent: {most_common[0]} with {most_common[1]} occurrences")

# Find levels with > 1 occurrence
frequent_levels = [level for level, count in counts.items() if count > 1]
print(f"Levels with > 1 occurrence: {frequent_levels}")

# Expected output:
# Log Level Frequency:
#   ERROR     4 (40.0%) ████████████████████
#   INFO      3 (30.0%) ██████████████
#   WARNING   3 (30.0%) ██████████████
#
# Most frequent: ERROR with 4 occurrences
# Levels with > 1 occurrence: ['ERROR', 'INFO', 'WARNING']
```

**Solution approach:**
1. Extract log level from each line (split by space, take index 3)
2. Feed all levels to `Counter`
3. Use `most_common()` to find the most frequent
4. Filter for levels appearing more than once

---

### Exercise 2: Group EC2 Instances by Region Using `defaultdict`

**Goal:** Use `defaultdict(list)` to group instances by region.

```python
from collections import defaultdict

# Simulated EC2 instance data
ec2_instances = [
    {"instance_id": "i-0a1b2c3d", "region": "us-east-1", "type": "t3.medium", "status": "running"},
    {"instance_id": "i-4e5f6g7h", "region": "us-east-1", "type": "t3.large", "status": "running"},
    {"instance_id": "i-8i9j0k1l", "region": "eu-west-1", "type": "t3.medium", "status": "stopped"},
    {"instance_id": "i-2m3n4o5p", "region": "us-west-2", "type": "t3.small", "status": "running"},
    {"instance_id": "i-6q7r8s9t", "region": "eu-west-1", "type": "t3.large", "status": "running"},
    {"instance_id": "i-0u1v2w3x", "region": "us-east-1", "type": "t3.medium", "status": "stopped"},
    {"instance_id": "i-4y5z6a7b", "region": "ap-southeast-1", "type": "t3.medium", "status": "running"},
    {"instance_id": "i-8c9d0e1f", "region": "us-west-2", "type": "t3.large", "status": "running"},
]

# Group by region
by_region = defaultdict(list)
for instance in ec2_instances:
    by_region[instance["region"]].append(instance)

print("EC2 Instances by Region:")
print("=" * 60)
for region, instances in sorted(by_region.items()):
    print(f"\n{region} ({len(instances)} instances):")
    running = sum(1 for i in instances if i["status"] == "running")
    stopped = sum(1 for i in instances if i["status"] == "stopped")
    print(f"  Running: {running}, Stopped: {stopped}")
    for inst in instances:
        print(f"    {inst['instance_id']} | {inst['type']} | {inst['status']}")

# Count by instance type across all regions
type_counts = defaultdict(int)
for instance in ec2_instances:
    type_counts[instance["type"]] += 1

print("\n\nInstance Type Distribution:")
for inst_type, count in sorted(type_counts.items(), key=lambda x: -x[1]):
    print(f"  {inst_type}: {count}")

# Find regions with stopped instances
regions_with_stopped = [region for region, instances in by_region.items()
                         if any(i["status"] == "stopped" for i in instances)]
print(f"\nRegions with stopped instances: {regions_with_stopped}")

# Expected output shows grouping, running/stopped counts per region
# us-east-1: 3 instances (2 running, 1 stopped), etc.
```

**Solution approach:**
1. Create `defaultdict(list)`
2. Iterate instances, append to region list
3. Calculate running/stopped counts per region
4. Show distribution by type

---

### Exercise 3: Benchmark `list.append` vs `list.insert(0)`

**Goal:** Empirically demonstrate O(1) amortized vs O(n) for these operations.

```python
import time
import sys

def benchmark_append(n):
    """Append to end — O(1) amortized."""
    lst = []
    start = time.perf_counter()
    for _ in range(n):
        lst.append(None)
    elapsed = time.perf_counter() - start
    return elapsed

def benchmark_insert_front(n):
    """Insert at front — O(n) each time."""
    lst = []
    start = time.perf_counter()
    for _ in range(n):
        lst.insert(0, None)
    elapsed = time.perf_counter() - start
    return elapsed

print("Comparing list.append vs list.insert(0)")
print("=" * 60)
print(f"{'N':>10} | {'append':>12} | {'insert(0)':>12} | ratio")
print("-" * 60)

sizes = [1_000, 2_000, 4_000, 8_000, 16_000]
append_times = []
insert_times = []

for n in sizes:
    t_append = benchmark_append(n)
    t_insert = benchmark_insert_front(n)
    ratio = t_insert / t_append if t_append > 0 else float('inf')
    print(f"{n:>10,} | {t_append:>10.6f}s | {t_insert:>10.6f}s | {ratio:>8.1f}x")
    append_times.append(t_append)
    insert_times.append(t_insert)

print("\n" + "=" * 60)
print("Analysis:")
print("  - append time stays relatively constant (amortized O(1))")
print("  - insert(0) time grows linearly with N (true O(n) per operation)")
print("  - Doubling N roughly doubles insert(0) time, confirming O(n)")
print("\nExpected: insert(0) should be ~N times slower than append")

# Verify growth rate
print("\nGrowth rate check (insert(0) time ratios):")
for i in range(1, len(sizes)):
    ratio = insert_times[i] / insert_times[i-1]
    n_ratio = sizes[i] / sizes[i-1]
    print(f"  N={sizes[i]:,} / N={sizes[i-1]:,} -> time ratio={ratio:.2f}, N ratio={n_ratio:.2f}")
```

**Expected output:**

```
Comparing list.append vs list.insert(0)
============================================================
         N |      append |   insert(0) |     ratio
------------------------------------------------------------
     1,000 |   0.000034s |   0.000089s |      2.6x
     2,000 |   0.000067s |   0.000368s |      5.5x
     4,000 |   0.000132s |   0.001471s |     11.1x
     8,000 |   0.000265s |   0.005877s |     22.2x
    16,000 |   0.000530s |   0.023519s |     44.4x
```

The key observation: when N doubles, insert(0) time roughly doubles (ratio growth is ~2x per doubling), confirming O(n) complexity. Append time grows much more slowly (amortized O(1)).

---

### Exercise 4: Tuple is Hashable, List is Not

**Goal:** Demonstrate why tuples work as dict keys but lists don't.

```python
# The core demonstration
print("=== Tuple as dict key (works) ===")
location_key = ("us-east-1", "vpc-a1b2c3d")
config_by_location = {
    location_key: {"az": "us-east-1a", "instance_type": "t3.medium", "count": 3},
    ("eu-west-1", "vpc-d4e5f6"): {"az": "eu-west-1b", "instance_type": "t3.large", "count": 1},
}

print(f"Key: {location_key}")
print(f"Value: {config_by_location[location_key]}")
print(f"Hash of key: {hash(location_key)}")

# Attempt with list — this FAILS
print("\n=== List as dict key (FAILS) ===")
try:
    bad_key = ["us-east-1", "vpc-a1b2c3d"]  # List is mutable, not hashable
    config_by_location[bad_key] = {"error": "this won't work"}
except TypeError as e:
    print(f"TypeError: {e}")
    print("Lists are mutable — their hash would change if contents change")
    print("Therefore lists cannot be dict keys (or set members)")

# Tuples with hashable content are hashable
print("\n=== Tuple hashability requirements ===")
# Hashable tuple
t1 = (1, 2, "hello", 3.14)
print(f"(1, 2, 'hello', 3.14) -> hash: {hash(t1)}")

# Tuple containing a list — NOT hashable
try:
    t2 = (1, [2, 3], 4)
    print(f"hash((1, [2, 3], 4)) -> {hash(t2)}")
except TypeError as e:
    print(f"(1, [2, 3], 4) -> TypeError: {e}")
    print("Tuple with list element is NOT hashable — list is mutable")

# Use case: composite keys for service configuration
print("\n=== Practical use case: Service environment keys ===")
service_config = {
    ("nginx", "prod", "us-east-1"): {"replicas": 5, "memory": "512Mi"},
    ("nginx", "staging", "us-east-1"): {"replicas": 1, "memory": "256Mi"},
    ("redis", "prod", "us-east-1"): {"replicas": 3, "memory": "2Gi"},
}

# Look up by composite key
def get_service_config(service, env, region):
    return service_config.get((service, env, region), {})

print(f"nginx prod us-east-1: {get_service_config('nginx', 'prod', 'us-east-1')}")
print(f"nginx staging us-east-1: {get_service_config('nginx', 'staging', 'us-east-1')}")
print(f"postgres prod us-east-1: {get_service_config('postgres', 'prod', 'us-east-1')}")

# Tuples in a set
print("\n=== Tuples in a set ===")
unique_locations = {
    ("us-east-1", "vpc-a1b2c3d"),
    ("us-east-1", "vpc-e5f6g7h"),
    ("eu-west-1", "vpc-i9j0k1l"),
}
print(f"Unique VPCs: {len(unique_locations)}")
print(f"Contains (us-east-1, vpc-a1b2c3d): {('us-east-1', 'vpc-a1b2c3d') in unique_locations}")

# Lists can't be in a set either
try:
    bad_set = {[1, 2, 3]}
except TypeError as e:
    print(f"Set with list: TypeError: {e}")
```

**Expected output:**

```
=== Tuple as dict key (works) ===
Key: ('us-east-1', 'vpc-a1b2c3d')
Value: {'az': 'us-east-1a', 'instance_type': 't3.medium', 'count': 3}
Hash of key: 8478374393838383838

=== List as dict key (FAILS) ===
TypeError: unhashable type 'list'
Lists are mutable — their hash would change if contents change
Therefore lists cannot be dict keys (or set members)

=== Tuple hashability requirements ===
(1, 2, 'hello', 3.14) -> hash: 12345678901234567890
(1, [2, 3], 4) -> TypeError: unhashable type 'list'

=== Practical use case: Service environment keys ===
nginx prod us-east-1: {'replicas': 5, 'memory': '512Mi'}
nginx staging us-east-1: {'replicas': 1, 'memory': '256Mi'}
postgres prod us-east-1: {}

=== Tuples in a set ===
Unique VPCs: 3
Contains (us-east-1, vpc-a1b2c3d): True
Set with list: TypeError: unhashable type 'list'
```

---

## Summary

- **`list`**: Dynamic array — O(1) append/pop at end, O(n) at front. Use for stacks, append-heavy workloads.
- **`dict`**: Hash map — O(1) average lookup/insert. Python 3.7+ guarantees insertion order.
- **`set`**: Hash set — O(1) membership, union/intersection operations. Use for unique tracking.
- **`tuple`**: Immutable sequence — hashable, works as dict key. Use for composite keys.
- **`Counter`**: Frequency counting — `most_common()`, `elements()`. Perfect for log analysis.
- **`defaultdict`**: Auto-initializing dict — eliminates check-create pattern. Perfect for grouping.
- **`deque`**: Double-ended queue — O(1) at both ends. Use for queues, sliding windows, BFS.

**Key insight**: Python's built-in data structures ARE the DSA implementations. `list` is your dynamic array, `dict` is your hash map, `deque` is your linked list. Understanding their cost models is what makes you dangerous in technical interviews.