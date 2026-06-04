# Big-O Notation — The Language of Algorithm Performance

> *"I can write code that works. But can I write code that scales?"*

Big-O is how we answer that second question. It's the vocabulary that lets you communicate exactly how an algorithm's runtime (or memory usage) grows as input size grows. Every technical interview starts here. Not because interviewers are pedantic — but because the ability to reason about performance is what separates an engineer from a code monkey.

---

## 1. What Is Big-O?

### Formal Definition

Big-O notation describes the **upper bound** of a function's growth rate. In algorithm analysis, it tells us the worst-case growth of runtime (or space) as input size `n` approaches infinity.

We say `f(n) = O(g(n))` (read "f of n is big-O of g of n") if there exist positive constants `c` and `n₀` such that:

```
0 ≤ f(n) ≤ c · g(n)  for all n ≥ n₀
```

This means: **f(n) grows no faster than g(n)**. `g(n)` is the "dominant term" that sets the ceiling.

### Why "Upper Bound"?

Because we care about the worst case. An algorithm might be fast for small inputs or for certain data patterns, but we want to know its behavior under adversarial conditions — the hardest input it could face.

```
f(n) = O(g(n)) means: "f(n) will never grow faster than g(n)"
```

### The Three Notations You'll See

| Notation | Meaning | When to Use |
|----------|---------|-------------|
| **O(n)** — Big-O | Upper bound (worst case) | Always. This is the default. |
| **Ω(n)** — Omega | Lower bound (best case) | Theoretical minimum an algorithm needs |
| **Θ(n)** — Theta | Tight bound (both) | When upper and lower bound match |

You will see and use O() 99% of the time. Ω() and Θ() are for theoretical analysis, not interviews.

### Why We Care

When a recruiter asks "What's the time complexity of your solution?" they are not testing whether you memorized a formula. They are testing whether you can:

1. Look at code and reason about how it scales
2. Compare two approaches and pick the one that won't fall over at production scale
3. Communicate tradeoffs precisely (not "it's fast" but "it's O(n log n)")

A script that works on 100 records might break on 10,000,000. Big-O is how you predict that before it happens.

---

## 2. Common Complexities

### The Hierarchy (Fastest to Slowest)

```
O(1)       ← Constant
O(log n)   ← Logarithmic
O(n)       ← Linear
O(n log n) ← Linearithmic
O(n²)      ← Quadratic
O(2ⁿ)      ← Exponential
O(n!)      ← Factorial
```

### O(1) — Constant Time

The operation takes the same time regardless of input size.

**Python:**
```python
def get_first_element(lst: list) -> any:
    """Array index — O(1) regardless of list size."""
    return lst[0]

def hash_lookup(hmap: dict, key: str) -> any:
    """Dict key lookup — O(1) average."""
    return hmap.get(key, None)

def is_even(n: int) -> bool:
    """Arithmetic operation — O(1)."""
    return n % 2 == 0
```

**Go:**
```go
func getFirstElement[T any](slice []T) T {
    // Array/slice index access is O(1)
    return slice[0]
}

func hashLookup[K comparable, V any](m map[K]V, key K) (V, bool) {
    // Map lookup is O(1) average
    val, exists := m[key]
    return val, exists
}

func isEven(n int) bool {
    return n%2 == 0
}
```

Real-world O(1): Hash map lookup, array index access, pushing/popping from a stack.

---

### O(log n) — Logarithmic Time

Each step halves the problem size. The classic example: **binary search**.

**Python:**
```python
def binary_search(sorted_list: list[int], target: int) -> int:
    """
    Find target in a sorted list.
    Each iteration halves the search space → O(log n).
    """
    left, right = 0, len(sorted_list) - 1

    while left <= right:
        mid = (left + right) // 2  # Integer division

        if sorted_list[mid] == target:
            return mid
        elif sorted_list[mid] < target:
            left = mid + 1   # Target is in right half
        else:
            right = mid - 1  # Target is in left half

    return -1  # Not found
```

**Go:**
```go
func binarySearch(sorted []int, target int) int {
    left, right := 0, len(sorted)-1

    for left <= right {
        mid := left + (right-left)/2 // Avoid overflow

        if sorted[mid] == target {
            return mid
        } else if sorted[mid] < target {
            left = mid + 1
        } else {
            right = mid - 1
        }
    }

    return -1
}
```

**Why O(log n)?**

With each comparison, we eliminate half the remaining elements.

```
n = 1024 → 512 → 256 → 128 → 64 → 32 → 16 → 8 → 4 → 2 → 1
         10 steps  (2¹⁰ = 1024, so log₂(1024) = 10)
```

Doubling the input only adds one more step:

```
n = 1024 → log₂(1024) = 10 steps
n = 2048 → log₂(2048) = 11 steps
```

Real-world O(log n): Binary search in sorted arrays, balanced tree operations (BST search/insert when balanced), binary search in git's diff algorithm.

---

### O(n) — Linear Time

You look at every element once.

**Python:**
```python
def find_max(values: list[int]) -> int:
    """Single pass — O(n)."""
    max_val = values[0]
    for v in values:
        if v > max_val:
            max_val = v
    return max_val

def linear_search(haystack: list[int], needle: int) -> bool:
    """Check each element until found — O(n)."""
    for item in haystack:
        if item == needle:
            return True
    return False

def sum_list(values: list[int]) -> int:
    """Sum all elements — O(n)."""
    total = 0
    for v in values:
        total += v
    return total
```

**Go:**
```go
func findMax(values []int) int {
    maxVal := values[0]
    for _, v := range values {
        if v > maxVal {
            maxVal = v
        }
    }
    return maxVal
}

func linearSearch(haystack []int, needle int) bool {
    for _, item := range haystack {
        if item == needle {
            return true
        }
    }
    return false
}

func sumList(values []int) int {
    total := 0
    for _, v := range values {
        total += v
    }
    return total
}
```

Real-world O(n): Parsing a log file line by line, summing an array, finding an element in an unsorted array, iterating over a linked list.

---

### O(n log n) — Linearithmic Time

Linear time multiplied by log time. The complexity of efficient comparison-based sorting.

**Comparison:** Binary search is O(log n) per lookup. If you do that for every element in an array (n elements), you get O(n log n).

**Python:**
```python
def merge_sort(arr: list[int]) -> list[int]:
    """
    Classic merge sort — O(n log n) time, O(n) space.
    Divide: split array in half (log n splits)
    Conquer: sort each half (n total work per level)
    Combine: merge sorted halves (n work per level)
    → n levels × O(n) work = O(n log n)
    """
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])

    return merge(left, right)


def merge(left: list[int], right: list[int]) -> list[int]:
    """Merge two sorted arrays — O(n)."""
    result = []
    i = j = 0

    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1

    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

**Go:**
```go
func mergeSort(arr []int) []int {
    if len(arr) <= 1 {
        return arr
    }

    mid := len(arr) / 2
    left := mergeSort(arr[:mid])
    right := mergeSort(arr[mid:])

    return merge(left, right)
}

func merge(left, right []int) []int {
    result := make([]int, 0, len(left)+len(right))
    i, j := 0, 0

    for i < len(left) && j < len(right) {
        if left[i] <= right[j] {
            result = append(result, left[i])
            i++
        } else {
            result = append(result, right[j])
            j++
        }
    }

    result = append(result, left[i:]...)
    result = append(result, right[j:]...)
    return result
}
```

Real-world O(n log n): Merge sort, quicksort (average case), heap sort, most efficient comparison-based sorting.

---

### O(n²) — Quadratic Time

A nested loop where each element is compared with every other element.

**Python:**
```python
def bubble_sort(arr: list[int]) -> list[int]:
    """
    Bubble sort — O(n²) worst/average case.
    Two nested loops: for each element, scan the rest.
    """
    n = len(arr)
    for i in range(n):
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]
    return arr


def are_all_pairs_equal(arr: list[int]) -> bool:
    """Check if all pairs of elements are equal — O(n²)."""
    n = len(arr)
    for i in range(n):
        for j in range(i + 1, n):
            if arr[i] != arr[j]:
                return False
    return True


def print_multiplication_table(n: int) -> None:
    """Print n×n grid — O(n²)."""
    for i in range(1, n + 1):
        for j in range(1, n + 1):
            print(f"{i*j:4}", end="")
        print()
```

**Go:**
```go
func bubbleSort(arr []int) []int {
    n := len(arr)
    for i := 0; i < n; i++ {
        for j := 0; j < n-i-1; j++ {
            if arr[j] > arr[j+1] {
                arr[j], arr[j+1] = arr[j+1], arr[j]
            }
        }
    }
    return arr
}

func areAllPairsEqual(arr []int) bool {
    n := len(arr)
    for i := 0; i < n; i++ {
        for j := i + 1; j < n; j++ {
            if arr[i] != arr[j] {
                return false
            }
        }
    }
    return true
}
```

Real-world O(n²): Bubble sort, insertion sort, naive pair comparison, checking all pairs of rules in a firewall policy.

---

### O(2ⁿ) — Exponential Time

Growth doubles with each additional input element. These algorithms become intractable very quickly.

**Python:**
```python
def power_set(items: list) -> list[list]:
    """
    Generate all subsets of a set.
    For each item, you either include or exclude it → 2 choices per item.
    → 2ⁿ subsets total.
    """
    result = [[]]

    for item in items:
        # For each existing subset, create a new one with this item added
        new_subsets = []
        for subset in result:
            new_subsets.append(subset + [item])
        result.extend(new_subsets)

    return result


def fibonacci_exponential(n: int) -> int:
    """
    Naive recursive Fibonacci — O(2ⁿ).
    Each call spawns two more calls. Recursion tree has 2ⁿ nodes.
    DO NOT USE IN PRODUCTION.
    """
    if n <= 1:
        return n
    return fibonacci_exponential(n-1) + fibonacci_exponential(n-2)
```

**Go:**
```go
func powerSet(items []any) [][]any {
    result := [][]any{{}}

    for _, item := range items {
        newSubsets := make([][]any, 0)
        for _, subset := range result {
            newSubset := append([]any{item}, subset...)
            newSubsets = append(newSubsets, newSubset)
        }
        result = append(result, newSubsets...)
    }

    return result
}

func fibonacciExponential(n int) int {
    if n <= 1 {
        return n
    }
    return fibonacciExponential(n-1) + fibonacciExponential(n-2)
}
```

Real-world O(2ⁿ): Generating all subsets, naive recursive solutions to combinatorial problems, the Fibonacci problem without memoization.

---

### O(n!) — Factorial Time

Even worse than exponential. Grows faster than any exponential function.

**Python:**
```python
def generate_permutations(items: list) -> list[list]:
    """
    Generate all permutations of a list.
    n items can be arranged in n! ways.
    For n=10, that's 3,628,800 permutations.
    """
    result = []

    def backtrack(start: int):
        if start == len(items):
            result.append(items[:])
            return

        for i in range(start, len(items)):
            items[start], items[i] = items[i], items[start]
            backtrack(start + 1)
            items[start], items[i] = items[i], items[start]  # Backtrack

    backtrack(0)
    return result
```

**Go:**
```go
func generatePermutations(items []any) [][]any {
    result := [][]any{}

    var backtrack func(start int)
    backtrack = func(start int) {
        if start == len(items) {
            copy := make([]any, len(items))
            copyOf := append(copyOf, items...)
            result = append(result, copy)
            return
        }

        for i := start; i < len(items); i++ {
            items[start], items[i] = items[i], items[start]
            backtrack(start + 1)
            items[start], items[i] = items[i], items[start]
        }
    }

    backtrack(0)
    return result
}
```

Real-world O(n!): Traveling salesman problem (naive), generating all permutations, brute-force combinatorial optimization.

---

### Visual Comparison: Growth Rate

```
n = 10:
O(1)       ███  (1 step)
O(log n)  ████  (4 steps)
O(n)      ██████████  (10 steps)
O(n log n) ██████████████  (40 steps)
O(n²)     ████████████████████████████████████████  (100 steps)
O(2ⁿ)     █████████████████████████████████████████████████████ (1024 steps)
O(n!)     (3,628,800 steps — not printable)
```

---

## 3. Time Complexity Analysis — Step by Step

When analyzing a snippet, follow this method:

1. **Identify the input size** (what is `n`?)
2. **Count the fundamental operations** (comparisons, assignments, arithmetic)
3. **Express the count as a function of n**
4. **Identify the dominant term**
5. **Drop constants and lower-order terms**

### Example 1: Nested Loops

```python
def example_1(matrix: list[list[int]]) -> int:
    count = 0
    for row in matrix:           # O(n)
        for col in row:          # O(n)
            count += 1
    return count
```

Analysis:
- Input: `matrix` of size `n × n`
- Outer loop: `n` iterations
- Inner loop: `n` iterations per outer loop
- Total: `n × n = n²` operations
- **Answer: O(n²)**

### Example 2: Loop with Early Exit

```python
def example_2(sorted_arr: list[int], target: int) -> bool:
    for val in sorted_arr:      # O(n) worst case
        if val == target:
            return True          # Early exit if found
        if val > target:
            break               # Early exit for sorted array
    return False
```

Analysis:
- Loop could run `n` times in worst case (target not found or greater than all elements)
- Early exits don't change Big-O (we consider worst case)
- **Answer: O(n)**

### Example 3: Recursive Halving

```python
def example_3(n: int) -> int:
    if n <= 1:
        return 1
    return example_3(n // 2) + 1
```

Analysis:
- Each call reduces `n` by half
- Call chain: `n → n/2 → n/4 → ... → 1`
- Number of calls = `log₂(n)`
- **Answer: O(log n)**

### Example 4: Logarithm in Loop Condition

```python
def example_4(n: int) -> int:
    count = 0
    i = n
    while i > 0:
        count += 1
        i = i // 2
    return count
```

Analysis:
- `i` starts at `n`, halves each iteration
- Iterations = `log₂(n)`
- **Answer: O(log n)**

### Example 5: Counting Operations

```python
def example_5(arr: list[int], target: int) -> int:
    count = 0
    for i in range(len(arr)):       # n iterations
        if arr[i] == target:        # O(1) comparison
            count += 1              # O(1) assignment
    return count                     # O(1) return
```

Analysis:
- 1 comparison per element: `n` comparisons
- 1 assignment per match: at most `n` assignments
- All operations are O(1)
- Total: `O(n)`
- **Answer: O(n)**

---

## 4. Space Complexity — How Much Memory Does This Use?

Space complexity measures the additional memory an algorithm needs **relative to input size**. It includes:

- **Auxiliary space**: Extra memory created by the algorithm (temp arrays, recursion stack, etc.)
- **Total space**: Auxiliary space + input size

In Big-O discussions, "space complexity" usually means auxiliary space.

### Key Distinction: In-Place vs Out-of-Place

An **in-place** algorithm uses O(1) auxiliary space (sorting in place). An **out-of-place** algorithm needs extra space (merge sort needs O(n) temp array).

---

### Examples

#### O(1) Space — In-Place

**Python:**
```python
def swap_first_last(arr: list[int]) -> None:
    """Swaps first and last element. O(1) space."""
    if len(arr) < 2:
        return
    arr[0], arr[-1] = arr[-1], arr[0]


def reverse_in_place(arr: list[int]) -> list[int]:
    """Reverse array using two pointers — O(1) space."""
    left, right = 0, len(arr) - 1
    while left < right:
        arr[left], arr[right] = arr[right], arr[left]
        left += 1
        right -= 1
    return arr
```

**Go:**
```go
func swapFirstLast(arr []int) {
    if len(arr) < 2 {
        return
    }
    arr[0], arr[len(arr)-1] = arr[len(arr)-1], arr[0]
}

func reverseInPlace(arr []int) {
    left, right := 0, len(arr)-1
    for left < right {
        arr[left], arr[right] = arr[right], arr[left]
        left++
        right--
    }
}
```

Space: Only uses a few variables regardless of input size → **O(1)**

---

#### O(n) Space — Out-of-Place

**Python:**
```python
def merge_sort_with_space(arr: list[int]) -> list[int]:
    """Merge sort using separate arrays — O(n) space."""
    if len(arr) <= 1:
        return arr

    mid = len(arr) // 2
    left = merge_sort_with_space(arr[:mid])   # New array
    right = merge_sort_with_space(arr[mid:])  # New array

    return merge_sorted(left, right)


def clone_list(arr: list[int]) -> list[int]:
    """Creating a full copy — O(n) space."""
    return arr[:]  # New array same size as input
```

**Go:**
```go
func mergeSortWithSpace(arr []int) []int {
    if len(arr) <= 1 {
        return arr
    }

    mid := len(arr) / 2
    left := mergeSortWithSpace(arr[:mid])
    right := mergeSortWithSpace(arr[mid:])

    return mergeSorted(left, right)
}
```

Space: Recursively allocates new arrays that sum to O(n) total → **O(n)**

---

#### O(log n) Space — Recursive Call Stack

**Python:**
```python
def binary_search_recursive(sorted_arr: list[int], target: int, left: int = 0, right: int = None) -> int:
    """Binary search — O(log n) call stack depth."""
    if right is None:
        right = len(sorted_arr) - 1

    if left > right:
        return -1

    mid = (left + right) // 2

    if sorted_arr[mid] == target:
        return mid
    elif sorted_arr[mid] < target:
        return binary_search_recursive(sorted_arr, target, mid + 1, right)
    else:
        return binary_search_recursive(sorted_arr, target, left, mid - 1)
```

**Go:**
```go
func binarySearchRecursive(sortedArr []int, target, left, right int) int {
    if left > right {
        return -1
    }

    mid := left + (right-left)/2

    if sortedArr[mid] == target {
        return mid
    } else if sortedArr[mid] < target {
        return binarySearchRecursive(sortedArr, target, mid+1, right)
    } else {
        return binarySearchRecursive(sortedArr, target, left, mid-1)
    }
}
```

Space: Recursion depth is O(log n) → **O(log n) space** (vs O(1) for iterative version)

---

#### O(n²) Space — Building a Matrix

**Python:**
```python
def build_distance_matrix(points: list[tuple[int, int]]) -> list[list[int]]:
    """
    Build n×n distance matrix for all pairs.
    O(n²) space.
    """
    n = len(points)
    matrix = [[0] * n for _ in range(n)]

    for i in range(n):
        for j in range(n):
            dx = points[i][0] - points[j][0]
            dy = points[i][1] - points[j][1]
            matrix[i][j] = (dx*dx + dy*dy) ** 0.5

    return matrix
```

Space: N×N matrix = O(n²) → **O(n²)**

---

## 5. Best / Average / Worst Case

An algorithm's performance depends on the input. Big-O usually describes the **worst case**, but it's important to understand all three.

| Case | What It Means | When to Care |
|------|---------------|--------------|
| **Best** | Easiest possible input — algorithm performs optimally | Theoretical interest |
| **Average** | Typical/random input | System design, expected performance |
| **Worst** | Adversarial input — algorithm struggles most | Guarantees, real-time systems, security |

### Example: Linear Search

```python
def linear_search(arr: list[int], target: int) -> int:
    """Find target in unsorted array."""
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1
```

| Case | Scenario | Complexity |
|------|----------|------------|
| Best | Target at index 0 | O(1) |
| Average | Target somewhere in middle | O(n/2) → O(n) |
| Worst | Target not in array or at last position | O(n) |

### Example: Quicksort

```python
def quicksort(arr: list[int]) -> list[int]:
    """Quicksort — classic divide and conquer."""
    if len(arr) <= 1:
        return arr

    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]

    return quicksort(left) + middle + quicksort(right)
```

| Case | Scenario | Complexity |
|------|----------|------------|
| Best | Pivot always in middle, perfectly balanced partitions | O(n log n) |
| Average | Random input, pivot usually reasonable | O(n log n) |
| Worst | Pivot always smallest or largest element (already sorted input) | O(n²) |

### Why Worst Case Matters in Interviews

When an interviewer asks "What's the time complexity?" they usually mean **worst case** unless they specify otherwise. But it's good practice to mention all three cases:

> "Quicksort is O(n log n) on average and in the best case, but degrades to O(n²) in the worst case when the pivot selection is unlucky — for example, on already sorted input with median-of-three pivot strategy."

---

## 6. Amortized Analysis — Average Cost Per Operation

Sometimes an operation is expensive **occasionally** but cheap **most of the time**. Amortized analysis tells us the average cost per operation over a sequence of operations.

The key insight: occasional expensive operations are "paid for" by the many cheap operations that surround them.

### Example: Dynamic Array (Python list / Go slice) Append

**Python:**
```python
import sys

def demonstrate_amortized_append():
    """
    Python list append is O(1) amortized.
    When the underlying array fills up, Python:
    1. Allocates a new array 2x the size
    2. Copies all existing elements
    3. Appends the new element

    This resize is O(n), but it happens rarely.
    """
    # Start with empty list
    lst = []

    # Track resize events
    sizes = []
    for i in range(20):
        lst.append(i)
        sizes.append(len(lst))

    print("Sizes during append:", sizes)
    # [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20]

    # But the internal capacity doubles when full:
    # 0→1 (alloc), 1→2 (alloc), 2→4 (alloc), 4→8 (alloc), 8→16 (alloc)...


def show_internal_capacity():
    """Show how Python list capacity grows."""
    lst = []
    for i in range(10):
        lst.append(i)
        print(f"Length: {len(lst)}, Capacity: {sys.getsizeof(lst)} bytes")
```

**Go:**
```go
package main

import (
    "fmt"
)

func demonstrateAmortizedAppend() {
    // Go slices work similarly: append doubles capacity when full
    slice := []int{}

    for i := 0; i < 20; i++ {
        slice = append(slice, i)
        fmt.Printf("Length: %d, Capacity: %d\n", len(slice), cap(slice))
    }
}
```

### Why Amortized O(1)?

Consider n appends to a dynamic array:

```
Cost of all appends:
- n-1 cheap appends:  O(1) each
- 1 expensive resize: O(n) to copy

Total: O(n) + O(n) = O(2n) = O(n)
Per operation: O(n) / n = O(1)
```

Each element gets copied at most O(log n) times (because the array doubles each time). So total work is O(n) and amortized cost per element is O(1).

### Example: Hash Map Insertions

**Python:**
```python
def demonstrate_hash_map_resize():
    """
    Hash map insertions are O(1) average, but resize is O(n).
    When load factor exceeds threshold (e.g., 0.75), the table rehashes.
    """
    hmap = {}
    for i in range(1000):
        hmap[f"key_{i}"] = i
        # Occasional rehash when load factor exceeds 0.75

    # Each individual insert is O(1) amortized
    # But the occasional full resize is O(n)
```

**Go:**
```go
func demonstrateHashMapResize() {
    // Go's map also amortizes insertion cost
    m := make(map[string]int)

    for i := 0; i < 1000; i++ {
        m[fmt.Sprintf("key_%d", i)] = i
        // Map grows automatically, occasional O(n) resize
    }
}
```

### When Amortized Matters

- **Real-world performance**: Users care about sustained throughput, not worst single operation
- **System design**: Memory allocation strategies, connection pools, logging buffers
- **Data structures**: Dynamic arrays, hash maps, priority queues

In interviews, saying "O(1) amortized" shows you understand the distinction between worst-case single operation and average cost over many operations.

---

## 7. Big-O Cheat Sheet — Operations vs Data Structures

### Time Complexities at a Glance

| Data Structure | Access | Search | Insert | Delete | Space |
|----------------|--------|--------|--------|--------|-------|
| **Array** (static) | O(1) | O(n) | — | — | O(n) |
| **Dynamic Array** (Python list, Go slice) | O(1) | O(n) | O(1)* | O(n) | O(n) |
| **Singly Linked List** | O(n) | O(n) | O(1)* | O(1)* | O(n) |
| **Doubly Linked List** | O(n) | O(n) | O(1)* | O(1)* | O(n) |
| **Hash Map** (dict, map) | — | O(1)* | O(1)* | O(1)* | O(n) |
| **BST** (balanced) | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| **BST** (unbalanced) | O(n) | O(n) | O(n) | O(n) | O(n) |
| **Heap** (min/max) | O(1) | — | O(log n) | O(log n) | O(n) |
| **Stack** | O(1)* | — | O(1) | O(1) | O(n) |
| **Queue** | O(1)* | — | O(1) | O(1) | O(n) |
| **Trie** | O(m)** | O(m) | O(m) | O(m) | O(ALPHABET × m × n) |
| **Graph** (adjacency list) | — | O(V+E) | O(1) | O(1) | O(V+E) |
| **Graph** (adjacency matrix) | O(V²) | O(V²) | O(1) | O(1) | O(V²) |

*Amortized  
**m = length of string / key

### Sorting Algorithm Comparison

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes |
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | No |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| **Quicksort** | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | No |

### Array Operations (Python list)

| Operation | Time Complexity |
|-----------|----------------|
| Index `lst[i]` | O(1) |
| Append `lst.append(x)` | O(1) amortized |
| Insert `lst.insert(i, x)` | O(n) |
| Delete `lst.pop()` (end) | O(1) |
| Delete `lst.pop(i)` (middle) | O(n) |
| Slice `lst[a:b]` | O(b-a) |
| Sort `lst.sort()` | O(n log n) |
| Reverse `lst.reverse()` | O(n) |

### Map Operations (Python dict, Go map)

| Operation | Time Complexity |
|-----------|----------------|
| Lookup `m[key]` | O(1) amortized |
| Insert `m[key] = val` | O(1) amortized |
| Delete `del m[key]` | O(1) amortized |
| Membership `key in m` | O(1) amortized |
| Iteration `for k, v in m:` | O(n) |

---

## 8. DevOps Angle — Big-O in the Real World

Big-O isn't just academic. Here's how it shows up in infrastructure and cloud work:

### O(n) — Processing Logs

**Scenario:** You have N log lines and need to extract errors.

```python
def extract_errors(log_lines: list[str]) -> list[str]:
    """Parse N log lines to find errors — O(n)."""
    errors = []
    for line in log_lines:  # O(n) iterations
        if "ERROR" in line or "FATAL" in line:
            errors.append(line)
    return errors
```

**Infrastructure context:**
- A CI pipeline processing 50,000 build log lines
- A Prometheus exporter scraping 10,000 time series
- A log aggregator parsing 1GB of JSON logs

All scale linearly. Doubling log volume doubles processing time.

### O(log n) — Binary Search in Sorted Metrics

**Scenario:** You have sorted metric timestamps and need to find a time window.

```python
def find_metric_window(sorted_metrics: list[dict], start_ts: int, end_ts: int) -> list[dict]:
    """
    Find all metrics within a timestamp window.
    Binary search to find start — O(log n).
    Then collect until end_ts — O(k) where k = results.
    Total: O(log n + k).
    """
    # Binary search for start position
    left, right = 0, len(sorted_metrics) - 1
    while left <= right:
        mid = (left + right) // 2
        if sorted_metrics[mid]["timestamp"] < start_ts:
            left = mid + 1
        else:
            right = mid - 1

    start_idx = left

    # Collect results
    results = []
    for i in range(start_idx, len(sorted_metrics)):
        if sorted_metrics[i]["timestamp"] <= end_ts:
            results.append(sorted_metrics[i])
        else:
            break

    return results
```

**Infrastructure context:**
- Kubernetes event log search (sorted by timestamp)
- CloudWatch log Insights query on sorted events
- Finding the right time window in historical metrics

### O(n log n) — Sorting Security Rules

**Scenario:** You have N firewall rules and need to sort them by priority for evaluation.

```python
def sort_firewall_rules(rules: list[dict]) -> list[dict]:
    """
    Sort N firewall rules by priority.
    O(n log n) via merge/quick sort.
    """
    return sorted(rules, key=lambda r: r.get("priority", 0))
```

**Infrastructure context:**
- Sorting 1,000 IAM policies by specificity
- Ordering 10,000 route rules in a software-defined network
- Processing 50,000 CloudTrail events by timestamp

### O(n²) — Comparing All Pairs of Security Rules

**Scenario:** You need to find conflicting or redundant rules by comparing every pair.

```python
def find_duplicate_rules(rules: list[dict]) -> list[tuple[int, int]]:
    """
    Find all pairs of rules with identical criteria.
    O(n²) — comparing every pair.
    Use only when n is small (< 1,000).
    """
    duplicates = []
    for i in range(len(rules)):           # O(n)
        for j in range(i + 1, len(rules)):  # O(n)
            if rules_are_equivalent(rules[i], rules[j]):
                duplicates.append((i, j))
    return duplicates


def rules_are_equivalent(a: dict, b: dict) -> bool:
    """Check if two rules have the same effect."""
    return (
        a.get("protocol") == b.get("protocol") and
        a.get("port") == b.get("port") and
        a.get("action") == b.get("action") and
        set(a.get("source_ips", [])) == set(b.get("source_ips", []))
    )
```

**Infrastructure context:**
- Validating a Security Group rule set for conflicts
- Finding duplicate IAM policy statements
- Comparing 500 firewall rules for redundancy

**Warning:** For n > 10,000, O(n²) becomes painful. Use hashing or indexing for larger sets.

### O(2ⁿ) — Certificate Path Validation (Recursive)

**Scenario:** Recursive validation of certificate chains where each certificate could reference any of N CAs.

```python
def validate_cert_chain_recursive(cert: dict, trusted_certs: set, visited: set) -> bool:
    """
    Validate cert chain — O(2ⁿ) in worst case if many circular references.
    In practice: trust chain is short (3-5 certs), so O(2ⁿ) doesn't hit.
    """
    if cert["issuer"] in trusted_certs:
        return True

    if cert["issuer"] in visited:
        return False  # Circular reference

    visited.add(cert["issuer"])

    # In real implementation: would look up issuer cert and recurse
    # Worst case explores all possible paths

    return False
```

---

## 9. Exercises

### Exercise 1: Identify the Complexity

For each snippet, determine the time and space complexity.

**Python — Question 1:**
```python
def mystery_1(arr: list[int]) -> int:
    total = 0
    for i in range(len(arr)):
        total += arr[i]
    return total
```
**Answer:** O(n) time, O(1) space

---

**Python — Question 2:**
```python
def mystery_2(arr: list[int]) -> list[int]:
    result = []
    for i in arr:
        if i not in result:  # O(n) lookup in result list
            result.append(i)
    return result
```
**Answer:** O(n²) time (nested loop: outer iterates n times, inner does O(n) lookup in growing result list), O(n) space

---

**Python — Question 3:**
```python
def mystery_3(n: int) -> int:
    if n <= 1:
        return n
    return mystery_3(n-1) + mystery_3(n-2)
```
**Answer:** O(2ⁿ) time (exponential recursion tree), O(n) space (max recursion depth)

---

**Go — Question 4:**
```go
func mystery4(n int) int {
    result := 0
    for i := 0; i < n; i++ {
        for j := i; j < n; j++ {
            result += 1
        }
    }
    return result
}
```
**Answer:** O(n²) time (triangular nested loop: n + (n-1) + (n-2) + ... + 1 = n(n+1)/2)

---

**Go — Question 5:**
```go
func mystery5(items []int) []int {
    if len(items) <= 1 {
        return items
    }
    mid := len(items) / 2
    left := mystery5(items[:mid])
    right := mystery5(items[mid:])
    return merge(left, right)
}

func merge(a, b []int) []int {
    merged := make([]int, len(a)+len(b))
    i := 0
    for len(a) > 0 && len(b) > 0 {
        if a[0] <= b[0] {
            merged[i] = a[0]
            a = a[1:]
        } else {
            merged[i] = b[0]
            b = b[1:]
        }
        i++
    }
    copy(merged[i:], a)
    copy(merged[i+len(a):], b)
    return merged
}
```
**Answer:** O(n log n) time, O(n) space (merge sort)

---

### Exercise 2: Implement Binary Search (O(log n))

Write both an iterative and recursive binary search in Python and Go.

**Python — Iterative:**
```python
def binary_search_iterative(sorted_arr: list[int], target: int) -> int:
    """
    Iterative binary search — O(log n) time, O(1) space.
    """
    left, right = 0, len(sorted_arr) - 1

    while left <= right:
        mid = left + (right - left) // 2  # Avoids integer overflow

        if sorted_arr[mid] == target:
            return mid
        elif sorted_arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1  # Not found


# Test it
if __name__ == "__main__":
    arr = [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
    print(binary_search_iterative(arr, 7))   # 3
    print(binary_search_iterative(arr, 6))   # -1
    print(binary_search_iterative(arr, 1))   # 0
    print(binary_search_iterative(arr, 19))  # 9
```

**Python — Recursive:**
```python
def binary_search_recursive(sorted_arr: list[int], target: int, left: int = 0, right: int = None) -> int:
    """
    Recursive binary search — O(log n) time, O(log n) space (call stack).
    """
    if right is None:
        right = len(sorted_arr) - 1

    if left > right:
        return -1  # Base case: not found

    mid = left + (right - left) // 2

    if sorted_arr[mid] == target:
        return mid
    elif sorted_arr[mid] < target:
        return binary_search_recursive(sorted_arr, target, mid + 1, right)
    else:
        return binary_search_recursive(sorted_arr, target, left, mid - 1)


# Test it
if __name__ == "__main__":
    arr = [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
    print(binary_search_recursive(arr, 7))   # 3
    print(binary_search_recursive(arr, 6))   # -1
```

**Go — Iterative:**
```go
func binarySearchIterative(sortedArr []int, target int) int {
    left, right := 0, len(sortedArr)-1

    for left <= right {
        mid := left + (right-left)/2

        if sortedArr[mid] == target {
            return mid
        } else if sortedArr[mid] < target {
            left = mid + 1
        } else {
            right = mid - 1
        }
    }

    return -1
}

// Test in main()
func main() {
    arr := []int{1, 3, 5, 7, 9, 11, 13, 15, 17, 19}
    println(binarySearchIterative(arr, 7))  // 3
    println(binarySearchIterative(arr, 6))  // -1
}
```

**Go — Recursive:**
```go
func binarySearchRecursive(sortedArr []int, target, left, right int) int {
    if left > right {
        return -1
    }

    mid := left + (right-left)/2

    if sortedArr[mid] == target {
        return mid
    } else if sortedArr[mid] < target {
        return binarySearchRecursive(sortedArr, target, mid+1, right)
    } else {
        return binarySearchRecursive(sortedArr, target, left, mid-1)
    }
}

// Call with: binarySearchRecursive(arr, 7, 0, len(arr)-1)
```

---

### Exercise 3: Recursive vs Iterative Fibonacci — Space Complexity

Compare the space usage of three Fibonacci implementations.

**Python — Naive Recursive:**
```python
def fib_recursive(n: int) -> int:
    """
    O(2ⁿ) time, O(n) space.
    Call stack grows to depth n.
    Many overlapping subproblems.
    """
    if n <= 1:
        return n
    return fib_recursive(n - 1) + fib_recursive(n - 2)

# Space: O(n) due to recursion depth
# Problem: stack overflow for n > ~1000
```

**Python — Memoized Recursive:**
```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib_memoized(n: int) -> int:
    """
    O(n) time, O(n) space (memo cache + call stack).
    Each subproblem solved once, stored in cache.
    """
    if n <= 1:
        return n
    return fib_memoized(n - 1) + fib_memoized(n - 2)

# Space: O(n) for cache + O(n) for recursion depth
# But no redundant computation
```

**Python — Iterative:**
```python
def fib_iterative(n: int) -> int:
    """
    O(n) time, O(1) space.
    Only stores two previous values.
    The gold standard for production.
    """
    if n <= 1:
        return n

    prev, curr = 0, 1
    for _ in range(2, n + 1):
        prev, curr = curr, prev + curr

    return curr

# Space: O(1) — only two integers regardless of n
```

**Go — Iterative (Recommended):**
```go
func fibIterative(n int) int {
    if n <= 1 {
        return n
    }

    prev, curr := 0, 1
    for i := 2; i <= n; i++ {
        prev, curr = curr, prev+curr
    }

    return curr
}
```

### Comparison Table

| Implementation | Time | Space | Production Ready? |
|----------------|------|-------|-------------------|
| Naive recursive | O(2ⁿ) | O(n) | No — far too slow |
| Memoized recursive | O(n) | O(n) | Yes for small n, stack overflow risk |
| Iterative | O(n) | O(1) | **Yes — always use this** |

---

## 10. Key Takeaways

1. **Big-O describes upper bound** — worst-case growth rate as input approaches infinity.
2. **Drop constants and lower-order terms** — O(3n²) → O(n²).
3. **Identify the dominant term** — in O(n² + n), n² dominates → O(n²).
4. **Worst case is the default** unless specified otherwise.
5. **Amortized analysis** handles occasional expensive operations (append, hash insert).
6. **Space complexity** measures auxiliary memory, not input size.
7. **O(log n) appears everywhere** — binary search, balanced trees, halving strategies.
8. **O(n²) is rarely acceptable** for n > 1,000. Use better algorithms or data structures.

---

## Quick Reference Card

```
COMPLEXITY GUIDE
═══════════════════════════════════════════════════════════
O(1)       — Hash lookup, array index
O(log n)   — Binary search, balanced tree operations
O(n)       — Single loop, linear search
O(n log n) — Merge sort, quicksort (average)
O(n²)      — Nested loops, bubble sort
O(2ⁿ)      — Subsets, naive recursive Fibonacci
O(n!)      — All permutations

ANALYSIS STEPS
1. Identify what n represents
2. Count operations as function of n
3. Drop constants, keep dominant term
4. State worst-case unless asked otherwise

SPACE COMPLEXITY
In-place:    O(1)  — swap, reverse, sort in place
Linear:      O(n)  — new array, merge sort temp
Recursive:   O(log n) stack for binary search (recursive)
            O(n) stack for linear recursion (fib)
Matrix:      O(n²) — distance matrix, 2D grid
═══════════════════════════════════════════════════════════
```

---

## What's Next

After Big-O, the natural next topic in Stage 1 is **Logarithm Basics** — understanding why binary search is O(log n) requires understanding powers of 2 and log relationships. Then **Recursion Fundamentals** prepares you for the recursive algorithms in Stage 3 (binary search, merge sort, DFS, backtracking).

**Recap checklist:**
- [ ] Can you identify O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ) in code?
- [ ] Can you analyze a nested loop and compute its complexity?
- [ ] Do you understand the difference between time and space complexity?
- [ ] Can you explain amortized O(1) for dynamic array append?
- [ ] Can you implement binary search both iteratively and recursively?