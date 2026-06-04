# Stage 2 — Heaps

**Module:** stage2/heaps.md  
**Goal:** Understand heaps — array-backed binary tree, heapq in Python, top-k problems.  
**Prerequisites:** Stage 1 (Big-O), Python 101.4.

---

## 1. What Is a Heap?

A **heap** is a complete binary tree maintained so that the parent is always larger (max-heap) or smaller (min-heap) than its children.

```
Max-Heap:

           9
         /   \
        7     6
       / \   / \
      3   5 4   2

Array representation:
Index:  0   1   2   3   4   5   6
Value:  9   7   6   3   5   4   2

Parent(i)    = (i - 1) // 2
Left child   = 2 * i + 1
Right child  = 2 * i + 2
```

**Complete binary tree:** All levels filled except possibly the last, which fills left-to-right. This guarantees the tree has height O(log n).

**Heap property:**
- **Max-heap:** parent ≥ children — root is maximum
- **Min-heap:** parent ≤ children — root is minimum

---

## 2. Heap Operations

### Sift-Up (After Insert)

After inserting at the end, we may violate the heap property. Sift-up swaps the new element up until the heap property is restored.

```python
def sift_up(arr: list[int], i: int) -> None:
    """Move element at index i up to restore heap property."""
    while i > 0:
        parent = (i - 1) // 2
        if arr[i] > arr[parent]:  # max-heap
            arr[i], arr[parent] = arr[parent], arr[i]
            i = parent
        else:
            break
```

### Sift-Down (After Extract)

After removing the root (max or min), we replace it with the last element and sift it down.

```python
def sift_down(arr: list[int], i: int, n: int) -> None:
    """
    Move element at index i down to restore heap property.
    n = size of heap (arr may be larger).
    """
    while True:
        largest = i
        left = 2 * i + 1
        right = 2 * i + 2

        if left < n and arr[left] > arr[largest]:
            largest = left
        if right < n and arr[right] > arr[largest]:
            largest = right

        if largest != i:
            arr[i], arr[largest] = arr[largest], arr[i]
            i = largest
        else:
            break
```

### Cost Model

| Operation | Complexity |
|-----------|-----------|
| Insert | **O(log n)** |
| Extract Max/Min | **O(log n)** |
| Peek (root) | **O(1)** |
| Build heap (from array) | **O(n)** |

---

## 3. Python — heapq (Min-Heap)

Python's `heapq` is a min-heap. There is no built-in max-heap — negate values to simulate it.

```python
import heapq

# Create empty heap
heap = []

# Add items (heapify handles existing lists too)
heapq.heappush(heap, 5)
heapq.heappush(heap, 3)
heapq.heappush(heap, 7)
heapq.heappush(heap, 1)

# heap[0] is always the smallest
print(heap[0])  # 1

# Extract min
smallest = heapq.heappop(heap)
print(smallest)  # 1
print(heap[0])  # 3 (new smallest)

# Build heap from existing list (O(n))
arr = [5, 3, 7, 1, 9, 2]
heapq.heapify(arr)
print(arr[0])  # 1 (min)

# nlargest and nsmallest
arr = [1, 3, 5, 7, 9, 2, 4, 6, 8]
print(heapq.nlargest(3, arr))  # [9, 8, 7]
print(heapq.nsmallest(3, arr))  # [1, 2, 3]

# Heap push/pop together (atomic)
smallest = heapq.heappushpop(heap, 0)  # push 0, then pop
largest = heapq.heapreplace(heap, 100)  # pop smallest, then push 100
```

### Max-Heap in Python

```python
import heapq

# Negate values to get max-heap behavior
max_heap = []

heapq.heappush(max_heap, -10)  # store as -10
heapq.heappush(max_heap, -3)
heapq.heappush(max_heap, -7)

print(-max_heap[0])  # 3 (largest)

# Helper class for cleaner interface
class MaxHeap:
    def __init__(self):
        self.heap = []

    def push(self, val):
        heapq.heappush(self.heap, -val)

    def pop(self):
        return -heapq.heappop(self.heap)

    def peek(self):
        return -self.heap[0]

    def __len__(self):
        return len(self.heap)
```

---

## 4. Go — container/heap

Go's standard library provides a generic heap interface. You implement `sort.Interface` plus `Push` and `Pop`.

```go
package main

import (
    "container/heap"
    "fmt"
)

// MinIntHeap — min-heap of integers
type MinIntHeap []int

func (h MinIntHeap) Len() int           { return len(h) }
func (h MinIntHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h MinIntHeap) Swap(i, j int)    { h[i], h[j] = h[j], h[i] }

func (h *MinIntHeap) Push(x any) {
    *h = append(*h, x.(int))
}

func (h *MinIntHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[0 : n-1]
    return x
}

func main() {
    h := &MinIntHeap{}
    heap.Init(h)

    heap.Push(h, 5)
    heap.Push(h, 3)
    heap.Push(h, 7)
    heap.Push(h, 1)

    fmt.Println("Peek:", (*h)[0])        // 1
    fmt.Println("Pop:", heap.Pop(h))    // 1
    fmt.Println("Pop:", heap.Pop(h))    // 3
}
```

---

## 5. Priority Queue

A priority queue uses a heap. The highest (or lowest) priority element is always at the front.

```python
import heapq
from dataclasses import dataclass, field

@dataclass(order=True)
class Task:
    """Task with priority — lower number = higher priority."""
    priority: int
    description: str = field(compare=False)

    def __repr__(self):
        return f"Task(priority={self.priority}, desc={self.description!r})"

class PriorityQueue:
    """Min-heap priority queue (lower priority number = higher priority)."""
    def __init__(self):
        self._heap = []

    def enqueue(self, item: Task) -> None:
        heapq.heappush(self._heap, item)

    def dequeue(self) -> Task:
        return heapq.heappop(self._heap)

    def peek(self) -> Task:
        return self._heap[0]

    def __len__(self) -> int:
        return len(self._heap)

    def is_empty(self) -> bool:
        return len(self._heap) == 0


# Demo
pq = PriorityQueue()
pq.enqueue(Task(3, "Send weekly report"))
pq.enqueue(Task(1, "Database backup"))
pq.enqueue(Task(2, "Process payment"))
pq.enqueue(Task(5, "Rotate logs"))

while not pq.is_empty():
    print(pq.dequeue())

# Output:
# Task(priority=1, desc='Database backup')
# Task(priority=2, desc='Process payment')
# Task(priority=3, desc='Send weekly report')
# Task(priority=5, desc='Rotate logs')
```

---

## 6. Top-K Problems

The canonical use of a heap in DevOps.

### 6A — Top K Frequent Log Levels

```python
from collections import Counter
import heapq

def top_k_frequent_log_levels(log_lines: list[str], k: int) -> list[tuple[str, int]]:
    """
    Find top k most frequent log levels.
    O(n log k) — heap of size k.
    """
    # Count frequencies
    level_counts = Counter()
    for line in log_lines:
        parts = line.split()
        if len(parts) >= 2:
            level_counts[parts[1]] += 1

    # Use nlargest (heap under the hood)
    return level_counts.most_common(k)


# Example: top 2 log levels in a log file
logs = [
    "2026-06-04 10:00:00 INFO Starting server",
    "2026-06-04 10:00:01 ERROR Connection refused",
    "2026-06-04 10:00:02 INFO Request received",
    "2026-06-04 10:00:03 INFO Request received",
    "2026-06-04 10:00:04 WARN High memory usage",
    "2026-06-04 10:00:05 ERROR Connection refused",
    "2026-06-04 10:00:06 ERROR Connection refused",
    "2026-06-04 10:00:07 INFO Server ready",
]
print(top_k_frequent_log_levels(logs, 2))
# [('INFO', 4), ('ERROR', 3)]
```

### 6B — Top K Largest Numbers (Streaming)

```python
def top_k_largest_stream(numbers: list[int], k: int) -> list[int]:
    """
    Find top k largest numbers using a MIN-HEAP of size k.
    O(n log k) time, O(k) space.
    
    Strategy: Maintain a min-heap of size k.
    If heap has fewer than k elements, push.
    Otherwise, if current > heap[0], replace the smallest.
    """
    if k <= 0:
        return []

    heap = []
    for num in numbers:
        if len(heap) < k:
            heapq.heappush(heap, num)
        elif num > heap[0]:
            heapq.heapreplace(heap, num)

    return sorted(heap, reverse=True)


# Simulate streaming CPU readings
cpu_readings = [45, 72, 23, 88, 91, 65, 34, 78, 56, 99, 82, 73, 61]
print(top_k_largest_stream(cpu_readings, 3))  # [99, 91, 88]
```

### 6C — Merge K Sorted Log Files

```python
import heapq
from dataclasses import dataclass
from typing import Iterator

@dataclass
class LogEntry:
    timestamp: int
    content: str
    file_id: int = field(compare=False)

def merge_sorted_logs(log_streams: list[list[LogEntry]]) -> list[LogEntry]:
    """
    Merge multiple sorted log streams using a min-heap.
    O(N log k) where N = total entries, k = number of streams.
    """
    result = []
    heap = []

    # Initialize: push first entry from each stream
    for file_id, stream in enumerate(log_streams):
        if stream:
            entry = stream[0]
            heapq.heappush(heap, (entry.timestamp, file_id, 0, entry))

    while heap:
        timestamp, file_id, idx, entry = heapq.heappop(heap)
        result.append(entry)

        # Push next entry from the same stream
        next_idx = idx + 1
        if next_idx < len(log_streams[file_id]):
            next_entry = log_streams[file_id][next_idx]
            heapq.heappush(heap, (next_entry.timestamp, file_id, next_idx, next_entry))

    return result
```

---

## 7. DevOps Angle

| Use Case | Why Heap |
|----------|---------|
| **Kubernetes pod scheduling** | Scheduler uses min-heap to select highest priority pending pod |
| **Load balancer** | Select least loaded node from a min-heap of server loads |
| **SIEM event prioritization** | Process highest severity events first from a max-heap |
| **Merging metrics streams** | Merge sorted CloudWatch data streams |
| **Alert deduplication** | Track top-k most frequent alert types |
| **Resource cleanup order** | Process in order of priority (lowest priority = most urgent to free) |

```python
# Example: Kubernetes-style pod scheduling queue
class PodScheduler:
    """Simulate scheduling pods by priority (lower number = higher priority)."""
    def __init__(self):
        self.pending = []  # min-heap by priority

    def schedule(self, pod_name: str, priority: int) -> None:
        # Negate priority to simulate max-heap (lower number = more urgent)
        heapq.heappush(self.pending, (priority, pod_name))

    def pick_next(self) -> tuple[int, str]:
        """Pick highest priority (lowest number) pod to schedule."""
        return heapq.heappop(self.pending)

    def pending_count(self) -> int:
        return len(self.pending)


scheduler = PodScheduler()
scheduler.schedule("api-pod", priority=100)
scheduler.schedule("monitoring-pod", priority=50)  # more urgent
scheduler.schedule("background-worker", priority=200)

print(scheduler.pick_next())  # (50, 'monitoring-pod')
print(scheduler.pick_next())  # (100, 'api-pod')
```

---

## 8. Exercises

### Exercise 1: Implement Min-Heap from Scratch

```python
class MinHeap:
    """Implement min-heap with sift_up and sift_down."""
    def __init__(self):
        self.heap = []

    def push(self, val: int) -> None:
        # Add to end, sift up
        pass

    def pop(self) -> int:
        # Replace root with last, sift down
        pass

    def peek(self) -> int:
        pass

    def __len__(self) -> int:
        pass

# Verify heap property after each operation
```

### Exercise 2: Top K Frequent Metrics

```python
def top_k_frequent(metrics: list[tuple[str, float]], k: int) -> list[tuple[str, float]]:
    """
    Given a stream of (metric_name, value) tuples,
    return the k metrics with the highest total sum.
    O(n log k).
    """
    pass

# Example:
metrics = [
    ("cpu_usage", 45.2),
    ("memory_usage", 72.1),
    ("cpu_usage", 88.3),
    ("memory_usage", 65.0),
    ("disk_io", 23.4),
    ("cpu_usage", 91.2),
]
print(top_k_frequent(metrics, 2))
# [("cpu_usage", 224.7), ("memory_usage", 137.1)]
```

### Exercise 3: Find Median in a Data Stream

```python
import heapq

class MedianFinder:
    """
    Find median in a streaming data set.
    O(log n) per insertion, O(1) for median.
    
    Strategy: max-heap for lower half, min-heap for upper half.
    Keep heaps balanced (size differs by at most 1).
    
    median of [1,2,3] = 2
    median of [1,2] = (1+2)/2 = 1.5
    """
    def __init__(self):
        pass

    def add_num(self, num: float) -> None:
        pass

    def find_median(self) -> float:
        pass

# Test
mf = MedianFinder()
for num in [1, 2, 3, 4, 5]:
    mf.add_num(num)
    print(mf.find_median())
# 1.0, 1.5, 2.0, 2.5, 3.0
```

### Exercise 4: Go — Priority Queue

```go
// Implement a priority queue in Go using container/heap
// Supports: Push, Pop, Peek, Len
// Lower priority number = higher priority
```
