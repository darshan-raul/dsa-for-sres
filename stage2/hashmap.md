# Stage 2 — Hash Maps

**Module:** stage2/hashmap.md  
**Goal:** Understand hash maps deeply — how they work, their cost model, and when to reach for them.  
**Prerequisites:** Stage 1 (Big-O), Python 101.4 (data structures).

---

## 1. What Is a Hash Map?

A hash map stores key-value pairs. Given a key, you compute a **hash function** → an integer index → store/retrieve the value at that index.

```
key: "alice"  →  hash("alice") = 1349  →  index = 1349 % bucket_count = 7  →  store value at bucket[7]
key: "bob"    →  hash("bob")   = 2051  →  index = 2051 % bucket_count = 7  →  collision!
```

**Collision handling:** When two keys map to the same bucket, Python uses **chaining** — each bucket is a linked list of (key, value) pairs. When the list gets too long, Python rehashes into a larger table.

**Load factor:** `n / bucket_count`. When load factor exceeds ~0.66, Python rehashes (doubles bucket count). This is why `append` can be O(1) amortized — most inserts don't collide enough to degrade.

### Why Hash Maps Matter for DSA

Hash maps are the O(1) lookup hammer. Nearly every problem that involves:
- "Have I seen this before?" → use a hash set
- "Count occurrences of X" → use a hash map
- "Find the first unique" → hash map + second pass

...is solved with a hash map.

---

## 2. Cost Model

| Operation | Average Case | Worst Case |
|-----------|-------------|-----------|
| Insert `m[k] = v` | **O(1)** | O(n) — all keys collide |
| Lookup `m[k]` | **O(1)** | O(n) |
| Delete `del m[k]` | **O(1)** | O(n) |
| Search (scan values) | O(n) | O(n) |

**In practice:** Python's dict is one of the most optimized data structures in existence. Assume O(1) for everything unless you have a pathological hash function.

---

## 3. Python — dict

```python
# Creation
m = {}                              # empty
m = dict(name="alice", age=30)      # keyword args
m = dict([("a", 1), ("b", 2)])    # from list of tuples
m = {k: v for k, v in [("a", 1), ("b", 2)]}  # comprehension

# Insert
m["alice"] = 30

# Lookup — raises KeyError if missing
print(m["alice"])        # 30

# get — safe lookup
print(m.get("bob"))       # None (default)
print(m.get("bob", 0))    # 0 (default value)

# Key existence
if "alice" in m:          # O(1)
    print(m["alice"])

# Delete
del m["alice"]
popped = m.pop("bob")     # returns value, raises KeyError if missing

# Iterate
for key in m:             # iterate keys
    print(key, m[key])

for key, val in m.items(): # iterate key-value pairs
    print(key, val)

for val in m.values():     # iterate values
    print(val)

# Keys, values, items — views (dynamic)
keys = m.keys()    # dict_keys(['a', 'b'])
items = m.items()  # dict_items([('a', 1), ('b', 2)])

# Length
len(m)              # number of key-value pairs

# Update / Merge
m.update({"c": 3, "d": 4})  # merge another dict
```

### Insertion Order Guarantee (Python 3.7+)

Python dicts maintain **insertion order**. This is a CPython implementation detail guaranteed as of Python 3.7.

```python
m = {}
m["z"] = 26
m["a"] = 1
m["m"] = 13
print(list(m.keys()))  # ['z', 'a', 'm'] — insertion order preserved
```

---

## 4. Python — defaultdict and Counter

These are in `collections` and solve common patterns.

### defaultdict

```python
from collections import defaultdict

# defaultdict(type) — automatically creates missing keys
dd = defaultdict(int)   # default value for missing keys = 0
dd["a"] += 1             # works even if "a" wasn't there — starts at 0
print(dd["a"])           # 1
print(dd["b"])           # 0 — auto-created

# defaultdict(list) — for grouping
dd_list = defaultdict(list)
dd_list["region"].append("us-east-1")
dd_list["region"].append("us-west-2")
print(dd_list["region"])  # ['us-east-1', 'us-west-2']
print(dd_list["other"])  # [] — auto-created

# defaultdict(set)
dd_set = defaultdict(set)
dd_set["tag"].add("production")
dd_set["tag"].add("linux")
print(dd_set["tag"])     # {'production', 'linux'}

# defaultdict(lambda: 100) — custom default
```

### Counter

```python
from collections import Counter

# Count occurrences
logs = ["INFO", "ERROR", "INFO", "WARNING", "ERROR", "ERROR"]
counter = Counter(logs)
print(counter)            # Counter({'ERROR': 3, 'INFO': 2, 'WARNING': 1})

# Most common
print(counter.most_common(2))  # [('ERROR', 3), ('INFO', 2)]

# Element access (returns 0 if not found)
print(counter["DEBUG"])   # 0

# Arithmetic
c1 = Counter(["a", "b", "a"])
c2 = Counter(["a", "b", "c"])
print(c1 + c2)            # Counter({'a': 2, 'b': 2, 'c': 1})

# Single pass from iterator (lazy)
word_lengths = Counter(len(word) for word in open("/etc/hosts").read().split())
print(word_lengths.most_common(3))  # top 3 word lengths
```

---

## 5. Go — map

```go
// Creation
m := make(map[string]int)          // create empty map
m := map[string]int{}              // empty map literal
m := map[string]int{"alice": 30, "bob": 25}  // with data

// Insert / Update
m["alice"] = 31
m["charlie"] = 28

// Lookup — two-value form for safe access
val, ok := m["alice"]   // val=31, ok=true
val, ok := m["missing"]  // val=0 (zero value), ok=false

// Get — just use val, ignore ok
if age, ok := m["alice"]; ok {
    fmt.Println("Alice is", age)
}

// Key existence check
if _, ok := m["alice"]; ok {
    fmt.Println("Alice exists")
}

// Delete (no error if key missing)
delete(m, "alice")

// Length
n := len(m)

// Iterate — ORDER IS RANDOMIZED
for key, val := range m {
    fmt.Println(key, val)
}

// Only keys
for key := range m {
    fmt.Println(key)
}

// Only values
for _, val := range m {
    fmt.Println(val)
}
```

### Map Key Requirements

Keys must be **comparable** — can be used in a hash function. Valid: int, float, string, struct with comparable fields, arrays of comparable types. NOT valid: slices, maps, functions (not hashable).

```go
// Valid keys
_ = map[string]int{"a": 1}
_ = map[int]bool{1: true, 2: false}
_ = map[[3]int]string{{1, 2, 3}: "hello"}  // array is OK

// Invalid keys
// _ = map[[]int]string{}  // slices not comparable
// _ = map[func()]int{}     // functions not comparable
```

---

## 6. Hash Map Patterns for DSA

### Pattern 1: "Have I seen this before?"

```python
def contains_duplicate(nums: list[int]) -> bool:
    """O(n) time, O(n) space."""
    seen = set()
    for num in nums:
        if num in seen:   # O(1) average
            return True
        seen.add(num)
    return False

# Alternative: return len(nums) != len(set(nums))
```

### Pattern 2: Two Sum

```python
def two_sum(nums: list[int], target: int) -> tuple[int, int] | None:
    """
    O(n) time, O(n) space.
    For each number, check if (target - number) was seen before.
    """
    seen = {}  # value -> index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return (seen[complement], i)
        seen[num] = i
    return None

print(two_sum([2, 7, 11, 15], 9))   # (0, 1)
print(two_sum([3, 2, 4], 6))          # (1, 2)
```

### Pattern 3: Anagram Detection

```python
def is_anagram(s: str, t: str) -> bool:
    """
    Two strings are anagrams if they have the same character counts.
    O(n) time, O(1) space (character set is bounded by alphabet size).
    """
    if len(s) != len(t):
        return False

    count = defaultdict(int)
    for c1, c2 in zip(s, t):
        count[c1] += 1
        count[c2] -= 1

    return all(v == 0 for v in count.values())

# Alternative: sorted strings
# return sorted(s) == sorted(t)  # O(n log n)
```

### Pattern 4: Subarray Sum Equals K

```python
def subarray_sum(nums: list[int], k: int) -> int:
    """
    Number of contiguous subarrays that sum to k.
    O(n) time, O(n) space.
    Key insight: if prefix_sum[j] - prefix_sum[i] = k, then subarray i+1..j sums to k.
    """
    count = defaultdict(int)
    count[0] = 1  # empty prefix has sum 0
    prefix = 0
    result = 0

    for num in nums:
        prefix += num
        result += count[prefix - k]   # how many previous prefixes = current - k
        count[prefix] += 1

    return result

print(subarray_sum([1, 1, 1], 2))  # 2: [1,1] at index 0-1 and 1-2
```

### Pattern 5: LRU Cache

```python
from collections import OrderedDict

class LRUCache:
    """
    O(1) get and put using OrderedDict.
    Move-to-end on access, popitem(last=False) to evict oldest.
    """
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = OrderedDict()

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)  # evict LRU (oldest)
```

---

## 7. DevOps Angle

```python
# Feature flags: key = flag name, value = enabled
feature_flags = {
    "new_pricing_algorithm": True,
    "maintenance_mode": False,
    "max_connections_per_user": 100,
}

# Environment variable lookup — essentially a string→string hash map
import os
env = {k: v for k, v in os.environ.items()}
prod_region = env.get("AWS_REGION", "us-east-1")

# Metrics aggregation: metric_name → list of values
metrics = defaultdict(list)
for reading in sensor_readings:
    metrics[reading["name"]].append(reading["value"])

# Average per metric
averages = {name: sum(vals) / len(vals) for name, vals in metrics.items()}

# Resource grouping by tag
resources_by_tag = defaultdict(list)
for resource in aws_resources:
    for tag in resource.get("Tags", []):
        if tag["Key"] == "Environment":
            resources_by_tag[tag["Value"]].append(resource)

# Kubernetes label selector (simplified)
pods_by_label = defaultdict(list)
for pod in pods:
    if "production" in pod.labels.get("env", ""):
        pods_by_label["production"].append(pod)

# Log level frequency counter
from collections import Counter
log_levels = Counter(line.split()[2] for line in open("app.log") if len(line.split()) > 2)
print(log_levels.most_common(5))
```

---

## 8. Common Gotchas

### Python

```python
# GOTCHA: Using list as dict key
# d = {[1, 2]: "value"}  # TypeError: unhashable type 'list'

# GOTCHA: Modifying dict while iterating
m = {"a": 1, "b": 2}
# for key in m:            # RuntimeError: dictionary changed size during iteration
#     del m[key]

# CORRECT way to delete during iteration:
keys = list(m.keys())     # snapshot keys
for key in keys:
    if key == "a":
        del m[key]

# GOTCHA: defaultdict key existence
dd = defaultdict(int)
# dd["missing"] returns 0 (creates it) — but .get() without default returns None:
print(dd.get("missing"))  # None — not created by .get()

# GOTCHA: Hash collision attack
# If an attacker can craft keys that all hash to the same bucket,
# they can turn O(1) into O(n). Python 3.3+ uses random hash seed.
```

### Go

```go
// GOTCHA: Map is NOT thread-safe
// Concurrent writes cause panic. Use sync.RWMutex or sync.Map.

// GOTCHA: Iteration order is random
m := map[string]int{"a": 1, "b": 2, "c": 3}
for k, v := range m {  // different order each run
    fmt.Println(k, v)
}

// GOTCHA: Deleting a non-existent key is safe (no-op)
delete(m, "nonexistent")

// GOTCHA: Zero value for missing keys
m := map[string]int{}
val := m["missing"]   // val == 0, NOT an error
// Always check with two-value form:
if val, ok := m["missing"]; ok {
    fmt.Println(val)
} else {
    fmt.Println("key not found")
}

// GOTCHA: nil map
var m map[string]int
// Reading from nil map is safe (returns zero value)
// Writing to nil map PANICS
// Always initialize with make():
if m == nil {
    m = make(map[string]int)
}
```

---

## 9. Exercises

### Exercise 1: Word Frequency Counter

```python
from collections import Counter, defaultdict

def word_freq(text: str) -> dict[str, int]:
    """Count word frequencies. Case-insensitive."""
    words = text.lower().split()
    return dict(Counter(words))

def word_freq_defaultdict(text: str) -> dict[str, int]:
    """Same, but using defaultdict(int)."""
    freq = defaultdict(int)
    for word in text.lower().split():
        freq[word] += 1
    return dict(freq)

text = "the quick brown fox jumps over the lazy dog the fox"
print(word_freq(text))
# {'the': 2, 'quick': 1, 'brown': 1, 'fox': 2, 'jumps': 1, 'over': 1, 'lazy': 1, 'dog': 1}
```

### Exercise 2: First Unique Character

```python
def first_unique(s: str) -> int:
    """
    Return index of first non-repeating character.
    O(n) time, O(1) space (alphabet is bounded).
    
    Hint: count with Counter, then second pass to find first with count == 1.
    """
    # Your implementation
    pass

print(first_unique("leetcode"))    # 0 ('l')
print(first_unique("loveleetcode")) # 2 ('v')
```

### Exercise 3: Group Anagrams

```python
def group_anagrams(strs: list[str]) -> list[list[str]]:
    """
    Group strings that are anagrams together.
    O(n * k) time where k = average string length.
    
    Key insight: sorted string is the anagram key.
    {"eat": ["eat", "tea", "ate"], ...}
    """
    anagram_map = defaultdict(list)
    # Your code here
    pass

print(group_anagrams(["eat","tea","tan","ate","nat","bat"]))
# [['bat'], ['nat', 'tan'], ['ate', 'eat', 'tea']]
```

### Exercise 4: Go — Word Count with Map

```go
package main

import (
    "fmt"
    "strings"
)

func wordCount(text string) map[string]int {
    // Split on whitespace, count occurrences
    // O(n) time
}

func main() {
    text := "the quick brown fox jumps over the lazy dog the fox"
    counts := wordCount(text)
    for word, count := range counts {
        fmt.Printf("%s: %d\n", word, count)
    }
}
```

### Exercise 5: Subarray Sum Equals K

```python
def subarray_sum(nums: list[int], k: int) -> int:
    """
    Return the number of continuous subarrays whose sum equals k.
    O(n) time using prefix sum + hash map pattern.
    
    Hint: count[prefix_sum] tracks how many times we've seen this prefix sum.
    For each prefix sum, add count[prefix_sum - k] to result.
    
    Example: nums=[1,1,1], k=2
    prefix=1, count[1]=1, count[-1]=0, result=0
    prefix=2, count[2]=1, count[0]=1, result=1  → subarray [0:2]=[1,1]
    prefix=3, count[3]=1, count[1]=1, result=2  → subarray [1:3]=[1,1]
    """
    # Your implementation
    pass

print(subarray_sum([1, 1, 1], 2))   # 2
print(subarray_sum([1, 2, 3], 3))   # 2  ([1,2] and [3])
```

---

## 10. Quick Reference

```python
# Python dict
d = {}                           # empty
d = dict(a=1, b=2)               # from kwargs
d = {k: v for k, v in pairs}    # comprehension
d["key"] = value                  # insert/update
val = d["key"]                    # lookup (KeyError if missing)
val = d.get("key", default)       # safe lookup
"key" in d                        # O(1) membership
del d["key"]                      # delete
d.pop("key")                      # delete + return
len(d)                            # count
d.keys(), d.values(), d.items()   # views

# defaultdict
from collections import defaultdict
dd = defaultdict(int)             # default = 0
dd = defaultdict(list)           # default = []
dd = defaultdict(set)             # default = set()

# Counter
from collections import Counter
c = Counter(iterable)
c.most_common(n)                  # top n
c["key"]                          # count (0 if missing)
```

```go
// Go map
m := make(map[string]int)
m := map[string]int{"a": 1, "b": 2}
m["key"] = value
val, ok := m["key"]   // safe access
delete(m, "key")
len(m)
for k, v := range m {  // random order
    fmt.Println(k, v)
}
```
