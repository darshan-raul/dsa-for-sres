# Python 101.7 — Iterators, Generators, and itertools

**Module:** Python 101.7  
**Goal:** Master lazy evaluation patterns with iterators and generators, and leverage itertools for combinatorial algorithms.  
**Prerequisites:** Python 101.1–101.6 (variables, control flow, functions, data structures, OOP, file I/O).

---

## Why This Matters for DSA

Iterators and generators enable **lazy evaluation** — computing values on-demand instead of materializing entire collections:

| Pattern | Memory | Use Case |
|---------|--------|----------|
| `list(range(10**9))` | ~8GB | Crashes — don't do this |
| `iter(range(10**9))` | O(1) | Stream billions of values |
| Generator with `yield` | O(1) | Process 10GB file line by line |
| `itertools.combinations` | O(1) per combination | Generate combinations on-demand |

For Stage 3 (backtracking), `itertools.permutations` and `itertools.combinations` are **critical building blocks** — they generate all arrangements or combinations without pre-materializing them all.

---

## 1. Iterator Protocol — The Mechanics

### `__iter__` and `__next__`

```python
# Iterator protocol requires two methods:
# __iter__: returns the iterator itself
# __next__: returns next element or raises StopIteration

class Counter:
    """Simple iterator that counts from 1 to max."""
    
    def __init__(self, max_val: int):
        self.max_val = max_val
        self.current = 0
    
    def __iter__(self):
        return self  # iterators return themselves
    
    def __next__(self):
        self.current += 1
        if self.current > self.max_val:
            raise StopIteration  # signals "no more elements"
        return self.current

# Usage
counter = Counter(3)
for num in counter:
    print(num)  # prints 1, 2, 3
```

### `StopIteration` — How Loops Know When to Stop

```python
# When for loop exhausts an iterator, it catches StopIteration internally
# You rarely raise StopIteration explicitly — use it in custom iterators

def finite_generator():
    yield 1
    yield 2
    yield 3
    # function ends = implicit StopIteration

gen = finite_generator()
print(next(gen))  # 1
print(next(gen))  # 2
print(next(gen))  # 3
print(next(gen))  # StopIteration raised here
```

---

## 2. Iterables vs Iterators — What's the Difference

### The Key Distinction

```python
# Iterable: has __iter__, can be used in for loops
# Iterator: has __iter__ AND __next__, produces values one at a time

# list is iterable but NOT an iterator
my_list = [1, 2, 3]
print(hasattr(my_list, "__iter__"))   # True
print(hasattr(my_list, "__next__"))   # False

# iter(list) creates an iterator from the list
my_iter = iter(my_list)  # same as my_list.__iter__()
print(hasattr(my_iter, "__iter__"))   # True
print(hasattr(my_iter, "__next__"))   # True

# Iterators are stateful — they don't reset
print(next(my_iter))  # 1
print(next(my_iter))  # 2
print(next(my_iter))  # 3
print(next(my_iter))  # StopIteration

# To iterate again, create a new iterator
my_iter2 = iter(my_list)
print(next(my_iter2))  # 1 again
```

### Why This Matters

```python
# Common mistake: exhausting an iterator
results = map(str.upper, ["a", "b", "c"])
print(list(results))  # ['A', 'B', 'C']
print(list(results))  # [] — exhausted!

# Correct: create fresh iterator for each pass
results = map(str.upper, ["a", "b", "c"])
for r in results:
    print(r)  # prints A, B, C
```

---

## 3. `enumerate` — An Iterator That Counts

```python
# enumerate wraps any iterable and yields (index, value) tuples

fruits = ["apple", "banana", "cherry"]

# enumerate returns an iterator
e = enumerate(fruits)
print(type(e))  # <class 'enumerate'>

# Loop over it
for i, fruit in enumerate(fruits):
    print(f"{i}: {fruit}")

# Start from different index
for i, fruit in enumerate(fruits, start=1):
    print(f"{i}: {fruit}")  # 1: apple, 2: banana, 3: cherry

# Manual iteration
e = enumerate(["x", "y", "z"])
print(next(e))  # (0, 'x')
print(next(e))  # (1, 'y')
```

---

## 4. `map`, `filter`, `zip` — Lazy Evaluation

### `map` — Transform Each Element

```python
# map(function, iterable) — lazy, returns iterator
# Does NOT execute function until you iterate

numbers = [1, 2, 3, 4, 5]

# map returns an iterator (lazy)
squared = map(lambda x: x ** 2, numbers)

print(squared)  # <map object at 0x...> — no computation yet!

# Force evaluation by iterating
for sq in squared:
    print(sq)  # 1, 4, 9, 16, 25

# Or convert to list (materializes all)
squared_list = list(map(lambda x: x ** 2, numbers))
```

### `filter` — Keep Elements Matching Condition

```python
# filter(predicate, iterable) — lazy, returns iterator
# predicate returns True to keep, False to discard

numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

evens = filter(lambda x: x % 2 == 0, numbers)
print(evens)  # <filter object>

for num in evens:
    print(num)  # 2, 4, 6, 8, 10
```

### `zip` — Combine Iterables

```python
# zip(iterable1, iterable2, ...) — lazy, stops at shortest input

names = ["alice", "bob", "charlie"]
scores = [95, 87, 92]

z = zip(names, scores)
print(z)  # <zip object>

for name, score in z:
    print(f"{name}: {score}")

# Unzip with *
pairs = [("a", 1), ("b", 2), ("c", 3)]
names, nums = zip(*pairs)  # unzip
print(names)  # ('a', 'b', 'c')
print(nums)  # (1, 2, 3)
```

### Chaining Lazy Operations

```python
# Chain map and filter for efficient pipeline
numbers = range(1, 101)

# Square of even numbers greater than 50 — computed lazily
result = map(
    lambda x: x ** 2,
    filter(lambda x: x > 50 and x % 2 == 0, numbers)
)

# Only computes what we iterate
for val in result:
    print(val)  # first: 2704 (52^2), then 56^2=3136, etc.
```

---

## 5. Generators with `yield` — Memory-Efficient Lazy Evaluation

### How `yield` Works

```python
# Generator function — uses yield instead of return
def count_up_to(n):
    """Generator that yields 1, 2, 3, ..., n"""
    current = 0
    while current < n:
        current += 1
        yield current  # pauses function, returns value
    # function ends = StopIteration raised

counter = count_up_to(3)
print(type(counter))  # <class 'generator'>
print(next(counter))  # 1
print(next(counter))  # 2
print(next(counter))  # 3
print(next(counter))  # StopIteration
```

### Memory Efficiency — The Key Benefit

```python
# BAD: loads entire file into memory
def read_file_bad(path):
    with open(path, "r") as f:
        return f.readlines()  # returns list of ALL lines

# GOOD: yields one line at a time, O(1) memory
def read_file_good(path):
    with open(path, "r") as f:
        for line in f:
            yield line  # one line at a time

# Fibonacci with O(1) memory (keeps only last two values)
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

fib = fibonacci()
for _ in range(10):
    print(next(fib))  # 0, 1, 1, 2, 3, 5, 8, 13, 21, 34
```

### Real-World Generator: Streaming Log Processor

```python
def stream_logs(log_path: str):
    """Stream log entries from a potentially huge log file."""
    with open(log_path, "r") as f:
        for line in f:
            # Parse log line
            parts = line.split(" ")
            if len(parts) >= 4:
                yield {
                    "timestamp": parts[0],
                    "level": parts[2],
                    "message": " ".join(parts[3:]).strip()
                }

# Process 10GB log file with ~50MB RAM
for entry in stream_logs("/var/log/syslog"):
    if entry["level"] == "ERROR":
        print(f"ERROR at {entry['timestamp']}: {entry['message']}")
```

---

## 6. Generator Expressions — Lazy List Comprehension

```python
# List comprehension — evaluates IMMEDIATELY, returns list
squares_list = [x**2 for x in range(10)]  # [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# Generator expression — evaluates LAZILY, returns iterator
squares_gen = (x**2 for x in range(10))  # generator object, no computation

print(squares_list)  # list
print(squares_gen)    # <generator object>

# Iterate over generator
for sq in squares_gen:
    print(sq)

# Generator exhausted after one pass
for sq in squares_gen:
    print(sq)  # nothing — already exhausted
```

### When to Use Generator vs List Comprehension

```python
# Use list comprehension when:
# - You need to use the result multiple times
# - You need random access (indexing)
# - The result is small enough to fit in memory

# Use generator expression when:
# - Processing large datasets
# - One-pass processing (like writing to a file)
# - Feeding into another generator/iterator
```

---

## 7. `itertools.islice` — Slice Iterator Without Materializing

```python
import itertools

# islice(iterator, start, stop, step) — slice without indexing
# Works on any iterator, even infinite ones

# First 10 fibonacci numbers
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

# Take first 10 elements
for num in itertools.islice(fibonacci(), 10):
    print(num)  # 0, 1, 1, 2, 3, 5, 8, 13, 21, 34

# Skip first 5, take next 5
for num in itertools.islice(fibonacci(), 5, 10):
    print(num)  # 5, 8, 13, 21, 34

# Last 5 elements of a list (without reversing)
data = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
for item in itertools.islice(data, len(data) - 5, None):
    print(item)  # 5, 6, 7, 8, 9
```

---

## 8. `itertools.chain` — Concatenate Iterables Lazily

```python
import itertools

# chain(*iterables) — concatenate multiple iterables lazily
list1 = [1, 2, 3]
list2 = [4, 5, 6]
list3 = [7, 8, 9]

chained = itertools.chain(list1, list2, list3)
print(list(chained))  # [1, 2, 3, 4, 5, 6, 7, 8, 9]

# Memory efficient: elements computed on-demand
chained_gen = itertools.chain(
    range(10**6),      # million elements
    range(10**6, 2*10**6)
)
# Only uses memory for what we iterate

# chain.from_iterable — flatten one level
nested = [[1, 2], [3, 4], [5, 6]]
flat = itertools.chain.from_iterable(nested)
print(list(flat))  # [1, 2, 3, 4, 5, 6]
```

---

## 9. `itertools.product` — Cartesian Product

```python
import itertools

# product(*iterables, repeat=n) — cartesian product
# Generates all combinations by taking one from each iterable

# All combinations of size and color
sizes = ["S", "M", "L"]
colors = ["red", "blue"]

for combo in itertools.product(sizes, colors):
    print(combo)
# ('S', 'red'), ('S', 'blue'), ('M', 'red'), ('M', 'blue'), ('L', 'red'), ('L', 'blue')

# Generate test cases — all combinations of parameters
regions = ["us-east-1", "us-west-2"]
instance_types = ["t3.micro", "t3.medium", "m5.large"]
for region, itype in itertools.product(regions, instance_types):
    print(f"Testing {itype} in {region}")

# Repeat for generating pairs from same set
pairs = list(itertools.product(range(3), repeat=2))
print(pairs)  # [(0,0), (0,1), (0,2), (1,0), (1,1), (1,2), (2,0), (2,1), (2,2)]

# Useful for generating all tag combinations for testing
tags = ["env:prod", "env:staging", "env:dev"]
for tag_combo in itertools.product(tags, repeat=2):
    print(tag_combo)
```

---

## 10. `itertools.permutations` and `itertools.combinations`

> **⚠️ BACKTRACKING PREREQUISITE:** These are critical for Stage 3. Permutations and combinations are the foundation of backtracking algorithms that explore all possible arrangements or selections.

### `permutations` — All Orderings

```python
import itertools

# permutations(iterable, r=None) — all orderings of r elements
# If r=None, uses all elements

# All permutations of 3 elements
for p in itertools.permutations([1, 2, 3]):
    print(p)
# (1, 2, 3), (1, 3, 2), (2, 1, 3), (2, 3, 1), (3, 1, 2), (3, 2, 1)

# Permutations of length 2 from 3 elements
for p in itertools.permutations([1, 2, 3], r=2):
    print(p)
# (1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)

# Count permutations: P(n,r) = n! / (n-r)!
count = itertools.permutations([1, 2, 3, 4], r=2)
print(math.prod(range(len([1,2,3,4]) - 2 + 1, len([1,2,3,4]) + 1)))  # 12

# Real use: generate all possible ordering of tasks
tasks = ["setup", "deploy", "verify"]
for order in itertools.permutations(tasks):
    print(" -> ".join(order))
```

### `combinations` — All Selections (Order Doesn't Matter)

```python
import itertools

# combinations(iterable, r) — all r-element combinations
# Order DOES NOT matter: (1,2) and (2,1) are the same combination

# All 2-element combinations from 4 items
items = [1, 2, 3, 4]
for combo in itertools.combinations(items, 2):
    print(combo)
# (1, 2), (1, 3), (1, 4), (2, 3), (2, 4), (3, 4)

# All 3-element combinations
for combo in itertools.combinations(items, 3):
    print(combo)
# (1, 2, 3), (1, 2, 4), (1, 3, 4), (2, 3, 4)

# Count combinations: C(n,r) = n! / (r! * (n-r)!)
# C(5,2) = 10
pairs = list(itertools.combinations(range(5), 2))
print(len(pairs))  # 10

# Real use: generate all pairs of regions for cross-region testing
regions = ["us-east-1", "us-west-2", "eu-west-1"]
for src, dst in itertools.combinations(regions, 2):
    print(f"Test replication: {src} -> {dst}")
```

### `combinations_with_replacement`

```python
import itertools

# combinations_with_replacement — combinations with repetition allowed
colors = ["red", "blue", "green"]
for combo in itertools.combinations_with_replacement(colors, 2):
    print(combo)
# ('red', 'red'), ('red', 'blue'), ('red', 'green'),
# ('blue', 'blue'), ('blue', 'green'), ('green', 'green')
```

---

## 11. `itertools.cycle`, `itertools.repeat`, `itertools.count`

### `cycle` — Infinite Repetition

```python
import itertools

# cycle(iterable) — repeats iterable forever
colors = ["red", "green", "blue"]
cycler = itertools.cycle(colors)

for i, color in enumerate(cycler):
    print(color)
    if i >= 8:  # stop after 9 colors (3 full cycles)
        break
# red, green, blue, red, green, blue, red, green, blue

# Round-robin scheduler simulation
def round_robin(tasks, num_rounds):
    """Generate task assignments in round-robin order."""
    task_cycle = itertools.cycle(tasks)
    for _ in range(num_rounds):
        yield next(task_cycle)

tasks = ["task-a", "task-b", "task-c"]
for t in round_robin(tasks, 7):
    print(t)
# task-a, task-b, task-c, task-a, task-b, task-c, task-a
```

### `repeat` — Repeat Value Forever or N Times

```python
import itertools

# repeat(value, times=None) — repeat value forever or 'times' times
repeated = itertools.repeat("x", 3)
print(list(repeated))  # ['x', 'x', 'x']

# Use with map for constant value
squares = list(itertools.starmap(pow, [(2, 2), (3, 2), (4, 2)]))
# vs
squares = list(map(lambda x: x**2, [2, 3, 4]))
```

### `count` — Infinite Numeric Sequence

```python
import itertools

# count(start=0, step=1) — infinite counter
counter = itertools.count(start=1, step=2)  # 1, 3, 5, 7, 9, ...
print(next(counter))  # 1
print(next(counter))  # 3

# Enumerate with custom start and step
for i, val in zip(itertools.count(start=1, step=1), ["a", "b", "c"]):
    print(f"{i}: {val}")
# 1: a, 2: b, 3: c

# Label lines starting from 100
for line_num, line in zip(itertools.count(100), log_lines):
    print(f"{line_num}: {line}")
```

---

## 12. `itertools.accumulate` — Running Values

```python
import itertools

# accumulate(iterable, func=operator.add) — running totals/values
# func takes (accumulated, current) and returns new accumulated

from operator import add, mul, max as max_func

# Running sum (default)
data = [1, 2, 3, 4, 5]
print(list(itertools.accumulate(data)))
# [1, 3, 6, 10, 15]  (1, 1+2, 1+2+3, 1+2+3+4, 1+2+3+4+5)

# Running product
print(list(itertools.accumulate(data, mul)))
# [1, 2, 6, 24, 120]

# Running max
print(list(itertools.accumulate(data, max_func)))
# [1, 2, 3, 4, 5]

# Real use: track cumulative cost
daily_costs = [10.50, 8.25, 15.00, 12.75, 9.50]
cumulative = list(itertools.accumulate(daily_costs))
print(cumulative)
# [10.5, 18.75, 33.75, 46.5, 56.0]
```

---

## 13. `functools.reduce` — Fold Pattern

```python
from functools import reduce
from operator import add, mul, concat

# reduce(function, iterable, initial=None)
# Applies function cumulatively: f(f(f(a, b1), b2), b3)...
# Not as common in Python as in functional languages, but important for DSA

# Sum
numbers = [1, 2, 3, 4, 5]
total = reduce(add, numbers, 0)  # 15
print(total)

# Product
product = reduce(mul, numbers, 1)  # 120
print(product)

# Concatenate strings
words = ["Hello", " ", "World", "!"]
sentence = reduce(concat, words, "")
print(sentence)  # "Hello World!"

# Custom accumulator: find max
def find_max(a, b):
    return a if a > b else b

max_val = reduce(find_max, [3, 7, 2, 9, 4, 1])
print(max_val)  # 9

# Flatten a list of lists
nested = [[1, 2], [3, 4], [5, 6]]
flat = reduce(concat, nested, [])
print(flat)  # [1, 2, 3, 4, 5, 6]
```

---

## 14. DevOps实战

### Streaming Log Processing with Generator

```python
import re
from datetime import datetime
import itertools

def stream_nginx_logs(log_path: str):
    """Stream Nginx access log entries."""
    # Format: 192.168.1.1 - - [10/Oct/2024:13:55:36 +0000] "GET /api/users HTTP/1.1" 200 1234
    log_pattern = re.compile(
        r'(?P<ip>\S+)\s+\S+\s+\S+\s+\[(?P<timestamp>[^\]]+)\]\s+'
        r'"(?P<method>\S+)\s+(?P<path>\S+)\s+[^"]+"\s+'
        r'(?P<status>\d+)\s+(?P<size>\d+)'
    )
    
    with open(log_path, "r") as f:
        for line in f:
            match = log_pattern.search(line)
            if match:
                yield match.groupdict()

# Process logs: find 5xx errors
logs = stream_nginx_logs("/var/log/nginx/access.log")
errors = filter(lambda l: int(l["status"]) >= 500, logs)
for error in itertools.islice(errors, 10):
    print(f"{error['ip']} {error['path']} -> {error['status']}")
```

### Generate All Tag Permutations for Testing

```python
import itertools

def generate_tag_permutations(tag_options: dict):
    """Generate all combinations of tag key-value pairs for testing.
    
    Args:
        tag_options: {"Environment": ["prod", "staging"], "Region": ["us-east-1"]}
    
    Yields:
        dict with one value selected from each tag key
    """
    keys = list(tag_options.keys())
    value_lists = [tag_options[k] for k in keys]
    
    for combo in itertools.product(*value_lists):
        yield dict(zip(keys, combo))

# Generate all combinations for testing
tag_options = {
    "Environment": ["prod", "staging", "dev"],
    "Region": ["us-east-1", "us-west-2"],
    "Team": ["backend", "frontend"]
}

for tags in generate_tag_permutations(tag_options):
    print(tags)
# 12 combinations: 3 * 2 * 2
```

### Process S3 List Objects in Batches

```python
import json
import subprocess
import itertools

def list_s3_objects(bucket: str, prefix: str = ""):
    """Generator that yields S3 object keys one at a time."""
    cmd = [
        "aws", "s3", "api", "list-objects-v2",
        "--bucket", bucket,
        "--prefix", prefix,
        "--output", "json"
    ]
    
    result = subprocess.run(cmd, capture_output=True, text=True, check=True)
    data = json.loads(result.stdout)
    
    for obj in data.get("Contents", []):
        yield obj["Key"]

def process_in_batches(bucket: str, batch_size: int = 100):
    """Process S3 objects in batches for efficient API usage."""
    keys = list_s3_objects(bucket)
    
    for batch in itertools.islice(itertools.count(), 0, None, batch_size):
        batch_keys = list(itertools.islice(keys, batch_size))
        if not batch_keys:
            break
        print(f"Processing batch: {len(batch_keys)} objects")
        # Process batch (e.g., copy, delete, tag)
```

---

## Exercises

### Exercise 1: Generate All Permutations

**Goal:** Use `itertools.permutations` to generate all permutations of `[1, 2, 3]`.

```python
import itertools

def all_permutations(items):
    """Generate all permutations of the input items."""
    return itertools.permutations(items)

# Test
for p in all_permutations([1, 2, 3]):
    print(p)
# (1, 2, 3), (1, 3, 2), (2, 1, 3), (2, 3, 1), (3, 1, 2), (3, 2, 1)

# Count them
print(len(list(all_permutations([1, 2, 3]))))  # 6 (3! = 6)
```

### Exercise 2: Memory-Efficient Large File Generator

**Goal:** Write a generator that yields lines from a 10GB file one at a time without loading the file into memory.

```python
def stream_large_file(file_path: str):
    """Yield lines from a large file one at a time.
    
    Memory usage: O(1) — only one line buffered at a time.
    """
    with open(file_path, "r") as f:
        for line in f:
            yield line

# Usage — process 10GB file with minimal memory
line_count = 0
for line in stream_large_file("/var/log/syslog"):
    line_count += 1
    if line_count % 1000000 == 0:
        print(f"Processed {line_count} lines...")

print(f"Total lines: {line_count}")
```

### Exercise 3: Generate All Pairs with Combinations

**Goal:** Use `itertools.combinations` to generate all possible pairs from a list of 5 items.

```python
import itertools

def all_pairs(items):
    """Generate all 2-element combinations (pairs) from items."""
    return itertools.combinations(items, 2)

# Test with 5 items
items = ["a", "b", "c", "d", "e"]
pairs = list(all_pairs(items))
print(f"Total pairs: {len(pairs)}")  # C(5,2) = 10

for pair in pairs:
    print(pair)
# ('a', 'b'), ('a', 'c'), ('a', 'd'), ('a', 'e'),
# ('b', 'c'), ('b', 'd'), ('b', 'e'),
# ('c', 'd'), ('c', 'e'),
# ('d', 'e')
```

---

## Key Takeaways

1. **Iterators** have `__iter__` and `__next__`; `StopIteration` signals exhaustion.
2. **Iterables** only have `__iter__` — lists, strings, files, generators are all iterables.
3. **Generators** (functions with `yield`) produce values lazily — O(1) memory.
4. **`map`, `filter`, `zip`, `enumerate`** are lazy iterators — consume only when iterated.
5. **`itertools.islice`** slices any iterator without indexing or materializing.
6. **`itertools.chain`** concatenates multiple iterables lazily.
7. **`itertools.product`** generates cartesian product — all combinations of multiple sets.
8. **`permutations` and `combinations`** are critical for Stage 3 backtracking algorithms.
9. **`functools.reduce`** applies a function cumulatively — fold pattern for DSA.
10. **Generator expressions** `(x for x in iterable)` are lazy alternatives to list comprehensions.
