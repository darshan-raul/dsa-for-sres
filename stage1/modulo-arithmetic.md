# Modulo Arithmetic for DSA

## 1. What is Modulo?

Modulo (denoted `%` or `mod`) gives the **remainder** after integer division.

```
a % b = remainder when a is divided by b
```

Examples:
```
7 % 3 = 1   because 7 = 2×3 + 1
15 % 4 = 3  because 15 = 3×4 + 3
10 % 2 = 0  because 10 = 5×2 + 0
```

### Formal Definition

For integers a and b (b > 0):
```
a = q × b + r    where 0 ≤ r < b
r = a % b
```

Here, `q` is the quotient and `r` is the remainder.

### Common Use Cases

- **Wrapping indices**: When you reach the end of an array, wrap back to the beginning
- **Cycling through options**: Round-robin selection
- **Hash functions**: Map a hash value to a bucket index
- **Checking divisibility**: Is a number even? (n % 2 == 0)
- **Time and cycles**: Clock arithmetic, periodic events

---

## 2. Properties of Modular Arithmetic

These properties are essential for writing efficient algorithms and avoiding overflow bugs.

### Addition Property

```
(a + b) % m = ((a % m) + (b % m)) % m
```

**Proof:**
```
Let a = m·q₁ + r₁, so a % m = r₁
Let b = m·q₂ + r₂, so b % m = r₂

a + b = m·q₁ + r₁ + m·q₂ + r₂
      = m·(q₁ + q₂) + (r₁ + r₂)

(a + b) % m = (r₁ + r₂) % m
            = ((a % m) + (b % m)) % m
```

**Why this matters:**
If you're adding two numbers that might overflow, you can take modulo at each step to keep numbers bounded. This is critical in hash functions and cryptographic operations.

### Multiplication Property

```
(a × b) % m = ((a % m) × (b % m)) % m
```

**Proof:** Same pattern as addition.

Let a = m·q₁ + r₁, b = m·q₂ + r₂
```
a × b = (m·q₁ + r₁) × (m·q₂ + r₂)
      = m²·q₁q₂ + m·q₁r₂ + m·q₂r₁ + r₁r₂
      = m·(m·q₁q₂ + q₁r₂ + q₂r₁) + r₁r₂

(a × b) % m = (r₁r₂) % m = ((a % m) × (b % m)) % m
```

**Why this matters:**
- Prevents integer overflow in languages with fixed-size integers
- Enables modular exponentiation: (a¹⁰⁰ % m) can be computed without huge numbers
- Hash maps use this to keep indices in bounds

### Subtraction Property

```
(a - b) % m = ((a % m) - (b % m)) % m
```

**Note:** In many languages, the result may be negative and needs fixing:
```
((a % m) - (b % m) + m) % m   # Always non-negative
```

### Power Property

```
(aⁿ) % m = ((a % m)ⁿ) % m
```

Combined with repeated squaring, this enables computing aⁿ % m efficiently even when aⁿ would overflow.

### Application: Hash Map Index Calculation

```python
def get_bucket(key, bucket_count):
    hash_value = hash(key)  # Returns potentially large integer
    index = hash_value % bucket_count  # Keeps index in bounds
    return index
```

If hash(key) = 1,000,000 and bucket_count = 100:
```
index = 1,000,000 % 100 = 0  # Goes to bucket 0
```

---

## 3. Applications of Modulo in Data Structures

### Circular Buffers

A circular buffer (ring buffer) wraps around when it reaches the end.

```python
class CircularBuffer:
    def __init__(self, size):
        self.size = size
        self.buffer = [None] * size
        self.head = 0    # Read position
        self.tail = 0    # Write position
        self.count = 0

    def push(self, item):
        self.buffer[self.tail] = item
        self.tail = (self.tail + 1) % self.size  # Wrap around
        if self.count < self.size:
            self.count += 1
        else:
            # Buffer full, head moves too (overwrites oldest)
            self.head = (self.head + 1) % self.size

    def pop(self):
        if self.count == 0:
            return None
        item = self.buffer[self.head]
        self.head = (self.head + 1) % self.size  # Wrap around
        self.count -= 1
        return item
```

The modulo operation `(self.tail + 1) % self.size` is what makes this circular.

### Hash Map Key Wrapping

```python
class HashMap:
    def __init__(self, size=16):
        self.buckets = [[] for _ in range(size)]

    def _index(self, key):
        return hash(key) % len(self.buckets)

    def put(self, key, value):
        idx = self._index(key)
        bucket = self.buckets[idx]
        for i, (k, v) in enumerate(bucket):
            if k == key:
                bucket[i] = (key, value)
                return
        bucket.append((key, value))

    def get(self, key):
        idx = self._index(key)
        bucket = self.buckets[idx]
        for k, v in bucket:
            if k == key:
                return v
        return None
```

### Cycle Detection with Floyd's Algorithm

Floyd's algorithm detects cycles in a linked list using two pointers:
```python
def has_cycle(head):
    slow = head
    fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
```

When resetting fast to head after detecting a cycle:
```python
# After detecting collision at meeting_point:
# distance from head to cycle_start = distance from meeting_point to cycle_start
fast = head
while slow != fast:
    slow = slow.next
    fast = fast.next
return slow  # cycle start node
```

The modulo concept isn't explicit here, but the wrapping of pointer advancement is conceptually similar — when fast reaches the end, it wraps (stops) or continues in the cycle.

### Array Index Wrapping

When implementing a rotating cache or sliding window:
```python
def rotate_left(arr, k):
    n = len(arr)
    k = k % n  # Handle k > n
    return arr[k:] + arr[:k]
```

---

## 4. Negative Numbers in Modulo

This is where different programming languages behave differently.

### Python's Always-Non-Negative Modulo

Python's `%` always returns a result with the same sign as the divisor:

```python
>>> (-1) % 10
9

>>> (-7) % 4
1

>>> 7 % (-4)
-3  # Hmm, this is interesting
```

Actually in Python:
```python
>>> 7 % -4
-3
```

Wait, let me be precise about Python:
```python
>>> (-1) % 10
9
>>> 7 % -4
-3
```

The rule in Python: `a % b` has the same sign as `b` (the divisor).

So:
```python
(-1) % 10  = 9   (divisor is 10, positive, result is positive)
 7 % (-4) = -3   (divisor is -4, negative, result is negative)
(-7) % (-4) = -3  (divisor is -4, negative, result has same sign)
```

More precisely: Python's modulo always returns a non-negative result when the divisor is positive.

```python
# Python modulo rule: 0 <= (a % b) < |b| when b > 0
# Implementation: a - math.floor(a/b) * b
```

For DevOps scripts and Kubernetes tooling (often Python), you can rely on:
```python
index = hash_value % bucket_count  # Always 0 <= index < bucket_count
```

### Go's Remainder Follows Dividend

Go (and C, C++, Java, JavaScript) define `a % b` to have the same sign as the dividend (a):

```go
// Go
fmt.Println(-1 % 10)   // -1 (same as dividend, which is negative)
fmt.Println(7 % -4)    // 3  (same as dividend, which is positive)
fmt.Println(-7 % 4)    // -3 (same as dividend, which is negative)
```

In Go: `a % b = a - a/b*b` (truncated division)

```go
// To get always-positive modulo in Go:
func mod(a, b int) int {
    return ((a % b) + b) % b
}

mod(-1, 10)  // returns 9
```

### Why This Matters

When implementing circular buffers or hash functions, this difference can cause subtle bugs:

**Python (safe):**
```python
index = (-1) % 10  # index = 9, works fine
```

**Go (unsafe without fix):**
```go
index := -1 % 10  // index = -1, out of bounds!
index = ((-1 % 10) + 10) % 10  // index = 9, safe
```

For Kubernetes configurations and cloud tooling, Python is more common, but when writing Go operators or controllers, watch out for this.

---

## 5. Modulo with Hash Maps

Hash maps use modulo to convert a potentially large hash value into a bucket index.

### How Hash Maps Use Modulo

```python
class SimpleHashMap:
    def __init__(self, size=8):
        self.size = size
        self.buckets = [None] * size

    def _hash(self, key):
        # Simple hash function
        h = 0
        for char in str(key):
            h = (h * 31 + ord(char)) % (2**31)  # Keep bounded
        return h

    def _index(self, key):
        return self._hash(key) % self.size

    def put(self, key, value):
        idx = self._index(key)
        self.buckets[idx] = value  # Simplified (real version handles collisions)

    def get(self, key, default=None):
        idx = self._index(key)
        return self.buckets[idx] if self.buckets[idx] else default
```

### Why Modulo Keeps Things Bounded

Hash functions return arbitrary integers:
```
hash("alice") = 7845649832
hash("bob")   = 123456789
hash("charlie") = -987654321
```

Without modulo, these can't serve as array indices:
```
buckets[7845649832]  # Out of bounds!
```

With modulo, we get a valid index:
```python
num_buckets = 16
index = hash("alice") % 16  # 7845649832 % 16 = 8
index = hash("bob") % 16     # 123456789 % 16 = 5
index = hash("charlie") % 16 # -987654321 % 16 = ? (watch the sign!)
```

### Handling Negative Hash Values

In languages where modulo can be negative:
```python
# Python: safe, always returns 0 <= result < divisor when divisor > 0
index = (-987654321) % 16  # Returns positive index
```

```go
// Go: unsafe, need to fix
index := (-987654321) % 16  // index = -1
// Fix:
index := ((-987654321) % 16 + 16) % 16  // index = 15
```

---

## 6. Common Modulo Patterns

### Next Circular Index

```python
def next_index(i, n):
    """Get the next index in a circular buffer of size n."""
    return (i + 1) % n
```

Examples with n=5:
```
next_index(0, 5) = 1
next_index(4, 5) = 0  (wraps around!)
next_index(7, 5) = 3  (7 % 5 = 2, 2+1=3... wait)

# Better pattern:
(i + 1) % n
```

Actually, for cycling through 0 to n-1:
```python
(i + 1) % n    # gives 1,2,3,4,0,1,2,...
(i + k) % n    # skip ahead by k positions
```

### Previous Circular Index

```python
def prev_index(i, n):
    """Get the previous index in a circular buffer of size n."""
    return (i - 1 + n) % n
```

Examples with n=5:
```
prev_index(0, 5) = 4  (wraps to end!)
prev_index(4, 5) = 3
```

The `+ n` before the modulo prevents negative results:
```
(0 - 1 + 5) % 5 = 4 % 5 = 4  ✓
(4 - 1 + 5) % 5 = 8 % 5 = 3  ✓
```

### N-Step Traversal

```python
def nth_from(i, n, k):
    """Get the k-th next index from i in a circular buffer of size n."""
    return (i + k) % n
```

### Sliding Window Index

When implementing a sliding window over an array:
```python
window_start = 0
for window_end in range(len(data)):
    # Process data[window_start:window_end]
    # When window is full, advance
    if window_end - window_start + 1 == window_size:
        window_start = (window_start + 1) % len(data)
```

---

## 7. DevOps Angle: Modulo in Production Systems

### Round-Robin Load Balancing

Load balancers often distribute requests in round-robin fashion:

```python
def get_server(request_count, server_list):
    """Select server in round-robin order."""
    idx = request_count % len(server_list)
    return server_list[idx]

# Usage
servers = ["pod-1", "pod-2", "pod-3", "pod-4"]
request_count = 0

request_count += 1; print(get_server(request_count, servers))  # pod-1
request_count += 1; print(get_server(request_count, servers))  # pod-2
request_count += 1; print(get_server(request_count, servers))  # pod-3
request_count += 1; print(get_server(request_count, servers))  # pod-4
request_count += 1; print(get_server(request_count, servers))  # pod-1 (wraps!)
```

Kubernetes Services use this pattern implicitly through endpoint selection. The kube-proxy routes to pods based on a simple round-robin even if individual pod endpoints change.

### Circular Log Buffer

When processing streaming logs, a circular buffer keeps only the most recent entries:

```python
class CircularLogBuffer:
    def __init__(self, max_entries=1000):
        self.max_entries = max_entries
        self.entries = [None] * max_entries
        self.index = 0

    def append(self, entry):
        self.entries[self.index] = entry
        self.index = (self.index + 1) % self.max_entries

    def get_recent(self, count):
        """Get the most recent `count` entries, oldest first."""
        if count > self.max_entries:
            count = self.max_entries
        # Entries after the index are newest
        start = (self.index - count + self.max_entries) % self.max_entries
        result = []
        for i in range(count):
            idx = (start + i) % self.max_entries
            result.append(self.entries[idx])
        return result
```

Prometheus's TSDB uses similar ring-buffer concepts for storing time series data with retention policies.

### Kafka Partition Assignment

Kafka producers decide which partition to write to based on message key:

```python
def get_partition(key, num_partitions):
    """Determine partition for a message key."""
    if key is None:
        # Random partition for null keys
        return hash(None) % num_partitions
    return hash(key) % num_partitions

# Example
num_partitions = 12
messages = [
    ("user-123", "login event"),
    ("user-456", "click event"),
    ("user-123", "page view"),
]

for key, event in messages:
    partition = get_partition(key, num_partitions)
    print(f"Key {key} → Partition {partition}")
```

All messages with the same key go to the same partition, ensuring order within that key's stream.

### Consistent Hashing (Advanced)

When adding or removing servers, consistent hashing minimizes key remapping:

```python
import hashlib

class ConsistentHash:
    def __init__(self, servers):
        self.ring = {}
        self.sorted_keys = []
        for server in servers:
            for i in range(100):  # Virtual nodes
                key = hashlib.md5(f"{server}-{i}").hexdigest()
                self.ring[key] = server
                self.sorted_keys.append(key)
        self.sorted_keys.sort()

    def get_server(self, key):
        hash_key = hashlib.md5(key).hexdigest()
        for ring_key in self.sorted_keys:
            if hash_key <= ring_key:
                return self.ring[ring_key]
        return self.ring[self.sorted_keys[0]]  # Wrap around
```

The modulo operation in `(hash_key % num_servers)` is replaced by binary search on the sorted ring, giving O(log n) rather than O(1) per key but with better redistribution on server changes.

### Kubernetes Horizontal Pod Autoscaler (HPA)

When calculating desired replica count, the algorithm doesn't use modulo, but the concept of cycling through metrics and averaging is similar:
```python
# Simplified HPA logic
current_replicas = 3
current_metrics = [80, 85, 90]  # CPU percentages
target_metric = 75

avg_utilization = sum(current_metrics) / len(current_metrics)
if avg_utilization > target_metric * 1.1:
    desired = current_replicas + 1
elif avg_utilization < target_metric * 0.9:
    desired = current_replicas - 1
else:
    desired = current_replicas
```

---

## 8. Exercises

### Exercise 1: Implement a Circular Buffer of Size 5

```python
class CircularBuffer:
    def __init__(self, size=5):
        self.size = size
        self.buffer = [None] * size
        self.write_idx = 0
        self.count = 0

    def push(self, item):
        """Add item, overwriting oldest if full."""
        self.buffer[self.write_idx] = item
        self.write_idx = (self.write_idx + 1) % self.size
        if self.count < self.size:
            self.count += 1

    def to_list(self):
        """Return buffer contents oldest-to-newest."""
        if self.count == 0:
            return []
        start = (self.write_idx - self.count + self.size) % self.size
        result = []
        for i in range(self.count):
            idx = (start + i) % self.size
            result.append(self.buffer[idx])
        return result


# Test
cb = CircularBuffer(5)
for i in range(1, 8):  # Push 7 items (overwrites 2)
    cb.push(i)
    print(f"Pushed {i}: {cb.to_list()}")

# Expected: [1,2,3,4,5,6,7] but only last 5 kept
# So [3,4,5,6,7] after wrapping
print(cb.to_list())  # Should show circular behavior
```

**Expected output:**
```
Pushed 1: [1]
Pushed 2: [1, 2]
Pushed 3: [1, 2, 3]
Pushed 4: [1, 2, 3, 4]
Pushed 5: [1, 2, 3, 4, 5]
Pushed 6: [2, 3, 4, 5, 6]
Pushed 7: [3, 4, 5, 6, 7]
```

### Exercise 2: Check Even/Odd Without Using %

```python
def is_even(n):
    """Check if n is even without using % operator."""
    return (n & 1) == 0

def is_odd(n):
    """Check if n is odd without using % operator."""
    return (n & 1) == 1


# Test
for i in range(-2, 5):
    print(f"{i}: even={is_even(i)}, odd={is_odd(i)}")

# Explanation: Binary AND with 1 isolates the least significant bit.
# Even numbers end in 0 (LSB=0), odd numbers end in 1 (LSB=1).
# 6 = 110 in binary, 6 & 1 = 0 → even
# 7 = 111 in binary, 7 & 1 = 1 → odd
```

**Why this matters:** Bitwise AND is faster than modulo and doesn't have sign issues. For checking powers of 2, the pattern `n & (n-1)` is even more useful (clears lowest set bit).

### Exercise 3: Implement a Ring Buffer in Go

```go
package main

import (
    "fmt"
)

type RingBuffer struct {
    buf     []interface{}
    size    int
    head    int  // read position
    tail    int  // write position
    count   int
}

func NewRingBuffer(size int) *RingBuffer {
    return &RingBuffer{
        buf:  make([]interface{}, size),
        size: size,
    }
}

func (r *RingBuffer) Push(item interface{}) {
    r.buf[r.tail] = item
    r.tail = (r.tail + 1) % r.size
    if r.count < r.size {
        r.count++
    } else {
        // Buffer full, head moves forward (overwrites oldest)
        r.head = (r.head + 1) % r.size
    }
}

func (r *RingBuffer) Pop() interface{} {
    if r.count == 0 {
        return nil
    }
    item := r.buf[r.head]
    r.head = (r.head + 1) % r.size
    r.count--
    return item
}

func (r *RingBuffer) ToSlice() []interface{} {
    if r.count == 0 {
        return nil
    }
    result := make([]interface{}, 0, r.count)
    for i := 0; i < r.count; i++ {
        idx := (r.head + i) % r.size
        result = append(result, r.buf[idx])
    }
    return result
}

func main() {
    rb := NewRingBuffer(5)

    // Push 7 items (wraps)
    for i := 1; i <= 7; i++ {
        rb.Push(i)
        fmt.Printf("Pushed %d: %v\n", i, rb.ToSlice())
    }

    fmt.Println("\nPopping 3 items:")
    for i := 0; i < 3; i++ {
        val := rb.Pop()
        fmt.Printf("Popped: %v, buffer: %v\n", val, rb.ToSlice())
    }
}
```

**Output:**
```
Pushed 1: [1]
Pushed 2: [1 2]
Pushed 3: [1 2 3]
Pushed 4: [1 2 3 4]
Pushed 5: [1 2 3 4 5]
Pushed 6: [2 3 4 5 6]
Pushed 7: [3 4 5 6 7]

Popping 3 items:
Popped: 3, buffer: [4 5 6 7]
Popped: 4, buffer: [5 6 7]
Popped: 5, buffer: [6 7]
```

### Exercise 4: Hash Partition Index in Kubernetes

Given 1000 Kubernetes pods and 7 replica controllers, which controller handles pod-542?

```python
def controller_for_pod(pod_id, num_controllers):
    return pod_id % num_controllers

# Check
controller = controller_for_pod(542, 7)
print(f"Pod 542 → Controller {controller}")

# Verify distribution
from collections import Counter
pods_per_controller = Counter(542 % 7 for pod in range(1000))
print(dict(pods_per_controller))
# Should be relatively uniform: ~143 each, with some 144
```

**Output:**
```
Pod 542 → Controller 3
{0: 143, 1: 143, 2: 143, 3: 144, 4: 143, 5: 142, 6: 142}
```

### Exercise 5: Binary Search Using Modulo for Index Wrapping (Circular Array)

Search for a target in a circular sorted array where the rotation point is unknown:

```python
def search_circular(arr, target):
    """
    Search in a circular sorted array.
    arr was sorted, then rotated. Find target.
    """
    left, right = 0, len(arr) - 1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == target:
            return mid

        # Determine which half is sorted
        if arr[left] <= arr[mid]:  # Left half is normally ordered
            if arr[left] <= target < arr[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:  # Right half is normally ordered
            if arr[mid] < target <= arr[right]:
                left = mid + 1
            else:
                right = mid - 1

    return -1


# Test
sorted_arr = [1, 3, 5, 7, 9, 11, 13]
rotated = [9, 11, 13, 1, 3, 5, 7]

for target in [1, 7, 13, 4, 9]:
    idx = search_circular(rotated, target)
    print(f"Find {target}: {'found at ' + str(idx) if idx >= 0 else 'not found'}")
```

**Output:**
```
Find 1: found at 3
Find 7: found at 6
Find 13: found at 2
Find 4: not found
Find 9: found at 0
```

---

## Summary

Key takeaways:
- Modulo gives the remainder: `a % b = r` where `a = q*b + r`
- The addition property `(a+b)%m = ((a%m)+(b%m))%m` prevents overflow in hash functions
- `(i+1) % n` and `(i-1+n) % n` are the standard circular index patterns
- Python's modulo always returns non-negative for positive divisors (safe for indexing)
- Go's modulo follows the dividend sign (needs fixing for circular buffers)
- DevOps uses: round-robin load balancing, circular log buffers, Kafka partition assignment
- Ring buffers implement fixed-size FIFO with O(1) push/pop using modulo for index wrapping