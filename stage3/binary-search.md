# Binary Search

## 1. Binary Search Fundamentals

### The Core Premise

Binary search is an algorithm for finding a target value in a **sorted sequence**. It works by repeatedly dividing the search interval in half — a mechanism called **halving**. If the target is less than the middle element, search the left half. If greater, search the right half. If equal, found it.

This halving is what gives binary search its legendary efficiency. Where linear search examines each element one by one (O(n)), binary search eliminates half the remaining candidates with every comparison (O(log n)). On a sorted array of 1 million elements, linear search might need 1,000,000 comparisons in the worst case. Binary search needs at most 20.

### The Sorted Array Prerequisite

Binary search **requires** a sorted input. The algorithm's correctness depends entirely on the property that everything left of the middle is less than or equal to everything right of the middle (or vice versa, depending on ascending/descending order). Attempting binary search on an unsorted array produces garbage — you'll miss the target with high probability.

Some searches exploit this property in non-obvious ways:
- A **rotated sorted array** (a sorted array rotated at some pivot) is not fully sorted but has a hidden sorted property — one half is always sorted.
- A **monotonic function** output (e.g., f(x) = x^2) can be viewed as sorted over a domain, allowing binary search on the function's output.
- Searching over a **search space** (e.g., we need to find the minimum Speed such that a condition is met) can use binary search over a computed range.

Understanding *when* a problem can be reinterpreted as a sorted search is itself a key skill.

### O(log n) — What It Means in Practice

| Array Size (n) | Linear Search (O(n)) | Binary Search (O(log n)) |
|---|---|---|
| 10 | 10 worst case | 4 worst case |
| 100 | 100 | 7 |
| 1,000 | 1,000 | 10 |
| 10,000 | 10,000 | 14 |
| 1,000,000 | 1,000,000 | 20 |
| 10,000,000 | 10,000,000 | 23 |
| 1,000,000,000 | 1,000,000,000 | 30 |

For most practical interview problems, binary search over 1 billion items means at most 30 iterations.

The base of the logarithm is 2 (because we halve each step), not 10 or e. O(log₂ n) is commonly written as O(log n) because logarithmic bases differ only by a constant factor — which big O notation ignores.

### The Narrowing Mechanism

Binary search maintains a **search window** defined by two indices: `left` and `right`. Initially, the window covers the entire array: `[0, n-1]`. At each step:

1. Compute `mid = (left + right) // 2` (integer division, rounding down in Python 3).
2. Compare `arr[mid]` with the target.
3. If `arr[mid] == target` — found, return `mid`.
4. If `arr[mid] < target` — target can only be in the right half (since array is sorted ascending). Set `left = mid + 1`.
5. If `arr[mid] > target` — target can only be in the left half. Set `right = mid - 1`.

The key is `mid + 1` and `mid - 1`. Using just `mid` as the new boundary causes an infinite loop (off-by-one is the #1 binary search bug — covered in Section 5).

When `left > right`, the window is empty and the search has exhausted all possibilities — target is not present.

**Loop Invariant**: At every iteration, the target (if it exists) is guaranteed to be within the current `[left, right]` window. This invariant must be maintained when choosing new boundaries.

### Visual Example

Search for `7` in `[1, 3, 5, 7, 9, 11, 13]`:

```
Step 1: left=0, right=6, mid=3 → arr[3]=7 == 7 → found!
```

Search for `6` in `[1, 3, 5, 7, 9, 11, 13]`:

```
Step 1: left=0, right=6, mid=3 → arr[3]=7 > 6 → right = 2
Step 2: left=0, right=2, mid=1 → arr[1]=3 < 6  → left = 2
Step 3: left=2, right=2, mid=2 → arr[2]=5 < 6  → left = 3
Step 4: left=3, right=2 → left > right → not found
```

5 comparisons instead of potentially 7 with linear search.

## 2. Python Implementation

### Iterative Version

The iterative version is the preferred one in interviews — it's shorter, avoids stack overflow on large inputs, and is easy to read.

```python
def binary_search(arr: list[int], target: int) -> int:
    """
    Search for target in a sorted ascending array.
    Returns the index of target if found, -1 otherwise.
    
    Time: O(log n)
    Space: O(1)
    """
    left, right = 0, len(arr) - 1

    while left <= right:
        # Prefer left + (right - left) // 2 to avoid potential
        # integer overflow in languages like C/Java
        mid = left + (right - left) // 2

        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

**Key points**:
- `while left <= right` not `left < right` — the `=` matters when the target is the last element in the remaining window.
- `mid = left + (right - left) // 2` instead of `(left + right) // 2` avoids integer overflow. In Python this is not a practical concern (integers are arbitrary precision), but in Go or C it matters.
- `left = mid + 1` and `right = mid - 1` — never `mid` alone.

### Recursive Version

```python
def binary_search_recursive(arr: list[int], target: int, left: int = 0, right: int = None) -> int:
    """
    Recursive binary search.
    
    Time: O(log n)
    Space: O(log n) — due to call stack depth
    """
    if right is None:
        right = len(arr) - 1

    # Base case: window is empty
    if left > right:
        return -1

    mid = left + (right - left) // 2

    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search_recursive(arr, target, mid + 1, right)
    else:
        return binary_search_recursive(arr, target, left, mid - 1)
```

**When to prefer recursive**: almost never in production, but the recursive version is useful if you need to backtrack or inspect the search path. In interviews, the iterative version is almost always expected.

**Stack depth concern**: Python's default recursion limit is ~1000. With O(log n) depth (max 30 for 1B elements), recursion is fine in practice. But a bug causing infinite recursion will hit the limit.

### Testing the Implementation

```python
def test_binary_search():
    arr = [1, 3, 5, 7, 9, 11, 13]
    
    # Found cases
    assert binary_search(arr, 1) == 0
    assert binary_search(arr, 7) == 3
    assert binary_search(arr, 13) == 6
    
    # Not found cases
    assert binary_search(arr, 2) == -1
    assert binary_search(arr, 6) == -1
    assert binary_search(arr, 14) == -1
    
    # Edge cases
    assert binary_search([], 1) == -1               # empty array
    assert binary_search([42], 42) == 0             # single element found
    assert binary_search([42], 1) == -1            # single element not found
    
    print("All tests passed!")

test_binary_search()
```

## 3. Go Implementation

Go is increasingly common in backend/DevOps interviews. Here is the canonical implementation:

```go
package search

// BinarySearch searches for target in a sorted slice.
// Returns the index if found, -1 otherwise.
// Time: O(log n), Space: O(1)
func BinarySearch(arr []int, target int) int {
    left, right := 0, len(arr)-1

    for left <= right {
        mid := left + (right-left)/2 // avoid potential overflow

        if arr[mid] == target {
            return mid
        } else if arr[mid] < target {
            left = mid + 1
        } else {
            right = mid - 1
        }
    }

    return -1
}
```

**Go version with generic types** (Go 1.18+):

```go
package search

// Ordered is a constraint that includes all ordered types
type Ordered interface {
    ~int | ~int8 | ~int16 | ~int32 | ~int64 |
        ~uint | ~uint8 | ~uint16 | ~uint32 | ~uint64 |
        ~float32 | ~float64
}

// BinarySearchGeneric searches any ordered slice.
func BinarySearchGeneric[T Ordered](arr []T, target T) int {
    left, right := 0, len(arr)-1

    for left <= right {
        mid := left + (right-left)/2

        if arr[mid] == target {
            return mid
        } else if arr[mid] < target {
            left = mid + 1
        } else {
            right = mid - 1
        }
    }

    return -1
}
```

**Recursive in Go**:

```go
package search

func BinarySearchRecursive(arr []int, target, left, right int) int {
    if left > right {
        return -1
    }

    mid := left + (right-left)/2

    if arr[mid] == target {
        return mid
    } else if arr[mid] < target {
        return BinarySearchRecursive(arr, target, mid+1, right)
    } else {
        return BinarySearchRecursive(arr, target, left, mid-1)
    }
}
```

**Testing in Go**:

```go
package search

import "testing"

func TestBinarySearch(t *testing.T) {
    arr := []int{1, 3, 5, 7, 9, 11, 13}

    tests := []struct {
        name     string
        target   int
        expected int
    }{
        {"find first", 1, 0},
        {"find middle", 7, 3},
        {"find last", 13, 6},
        {"not found low", 2, -1},
        {"not found mid", 6, -1},
        {"not found high", 14, -1},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result := BinarySearch(arr, tt.target)
            if result != tt.expected {
                t.Errorf("BinarySearch(%v, %d) = %d; want %d", arr, tt.target, result, tt.expected)
            }
        })
    }
}
```

## 4. Finding Boundaries — Lower Bound and Upper Bound

Most interviewers aren't satisfied with knowing *if* a target exists — they want to find **where it begins** and **where it ends**. This is the lower bound / upper bound problem.

### Lower Bound (First Position)

Find the index of the **first occurrence** of target. If target is not present, return where it *would* be inserted to maintain sorted order (the insertion point).

```python
def lower_bound(arr: list[int], target: int) -> int:
    """
    Returns the index of the first occurrence of target.
    If target not found, returns the insertion point.
    
    Time: O(log n)
    Space: O(1)
    """
    left, right = 0, len(arr) - 1
    result = -1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            result = mid      # record this as a candidate
            right = mid - 1   # but keep searching LEFT for earlier occurrence
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result  # -1 if never found
```

Example: `arr = [1, 2, 2, 2, 3, 4]`, target = 2 → returns 1 (first 2 is at index 1).

### Upper Bound (Last Position)

Find the index of the **last occurrence** of target.

```python
def upper_bound(arr: list[int], target: int) -> int:
    """
    Returns the index of the last occurrence of target.
    If target not found, returns the insertion point.
    
    Time: O(log n)
    Space: O(1)
    """
    left, right = 0, len(arr) - 1
    result = -1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            result = mid      # record this as a candidate
            left = mid + 1    # keep searching RIGHT for later occurrence
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return result
```

Example: `arr = [1, 2, 2, 2, 3, 4]`, target = 2 → returns 3 (last 2 is at index 3).

### Combined: Count of Occurrences

```python
def count_occurrences(arr: list[int], target: int) -> int:
    """
    Count how many times target appears in sorted arr.
    Time: O(log n)
    Space: O(1)
    """
    lb = lower_bound(arr, target)
    ub = upper_bound(arr, target)
    
    if lb == -1:  # not found at all
        return 0
    
    return ub - lb + 1
```

### Python's Built-in: bisect

Python's standard library includes `bisect` which implements exactly these functions:

```python
import bisect

arr = [1, 2, 2, 2, 3, 4]

bisect.bisect_left(arr, 2)   # returns 1  (first position)
bisect.bisect_right(arr, 2)  # returns 4  (position after last 2)
bisect.bisect_left(arr, 5)   # returns 6  (insertion point for non-existent 5)
```

These built-ins are worth knowing — `bisect_left` is equivalent to `lower_bound`, and `bisect_right` is equivalent to `upper_bound` (the insertion point after all existing targets).

## 5. Common Pitfalls

### Pitfall 1: Off-by-One — Using `<` Instead of `<=`

```python
# WRONG — misses the target when it's the only element in the final window
while left < right:       # < is wrong here
    mid = left + (right - left) // 2
    ...
```

The `while left < right` variant terminates when `left == right`, but it never checks that one remaining element. The correct condition for a standard binary search is:

```python
while left <= right:      # <= is correct
    ...
```

When `left == right`, there's still exactly one element to check. With `<`, that element is never examined.

### Pitfall 2: Using `mid` as a Boundary

```python
# WRONG — causes infinite loop when arr[mid] < target
while left <= right:
    mid = left + (right - left) // 2
    if arr[mid] < target:
        left = mid        # BUG: mid not mid+1
```

The `left = mid` line means `left` never advances past `mid` when the target is in the right half. If `arr[mid] < target` and the target is never found because `mid` is already the smallest element that would point to it, you get an infinite loop. Always use `mid + 1` or `mid - 1`.

### Pitfall 3: Wrong Comparison Direction in Rotated Arrays

When searching a rotated sorted array (see Section 6), the comparison between `arr[mid]` and `arr[left]` matters. Many devs reverse the direction of one comparison, causing searches to look in the wrong half. The rule: always verify carefully which half is guaranteed to be sorted.

### Pitfall 4: Misinterpreting the Sorted Property

Not all sorted properties are obvious. Sometimes the array is not sorted, but the values produce a monotonic result when a function is applied to them. Binary search on the original array fails — but binary search on the *function outputs* works. The pitfall is not recognizing that the problem has a sorted property hidden inside it.

**Example**: Given `f(x) = x*x`, is `f(x)` sorted as x increases? Yes. So you can binary-search over x in the domain to find when f(x) crosses a threshold.

### Pitfall 5: Not Handling Empty Input

Always check for `len(arr) == 0` before entering the loop. A common oversight in code that passes all basic tests but crashes on an empty array edge case.

### Pitfall 6: Integer Overflow in Mid Calculation

In languages with fixed-width integers (C, Java, Go), `mid = (left + right) / 2` can overflow if `left` and `right` are large (near `INT_MAX`). The fix is `mid = left + (right - left) / 2`. In Python this is not an issue — integers are arbitrary precision — but the fix is a good habit and signals awareness of the issue.

### Pitfall 7: Confusion Between Insertion Point and "Not Found"

`lower_bound` and `bisect_left` return the insertion point even when the target is absent. Many candidates forget this and treat a returned index as proof of existence, leading to off-by-one bugs in subsequent logic.

## 6. Applications

### Application 1: Search in Rotated Sorted Array

**Problem**: Given a sorted array that was rotated at some pivot (e.g., `[3, 4, 5, 1, 2]`), find a target. Return the index or -1.

**Key Insight**: At least one half of the array is always sorted. Compare `arr[mid]` with `arr[left]`.
- If `arr[left] <= arr[mid]`, the **left half is sorted**.
  - If `target` is in `[arr[left], arr[mid])`, search left.
  - Else search right.
- Otherwise, the **right half is sorted**.
  - If `target` is in `[arr[mid+1], arr[right])`, search right.
  - Else search left.

```python
def search_rotated(arr: list[int], target: int) -> int:
    """
    Search for target in a rotated sorted array.
    Assumes array has no duplicates.
    
    Time: O(log n)
    Space: O(1)
    """
    if not arr:
        return -1

    left, right = 0, len(arr) - 1

    while left <= right:
        mid = left + (right - left) // 2

        if arr[mid] == target:
            return mid

        # Left half is sorted
        if arr[left] <= arr[mid]:
            if arr[left] <= target < arr[mid]:
                right = mid - 1
            else:
                left = mid + 1
        # Right half is sorted
        else:
            if arr[mid] < target <= arr[right]:
                left = mid + 1
            else:
                right = mid - 1

    return -1
```

**Test cases**:
```python
arr = [4, 5, 6, 7, 0, 1, 2]
assert search_rotated(arr, 0) == 4
assert search_rotated(arr, 3) == -1
assert search_rotated(arr, 4) == 0
assert search_rotated([1], 1) == 0
assert search_rotated([1], 0) == -1
```

The variant with duplicates makes this harder: you cannot tell which half is sorted when `arr[left] == arr[mid] == arr[right]`, and you must resort to linear search in that degenerate case, bringing worst-case time to O(n).

### Application 2: Find Peak Element

**Problem**: A peak element is one that is greater than its neighbors. Find any peak in O(log n).

**Key Insight**: Since the array is 1D and boundaries have no neighbors outside the array, a peak always exists. If `arr[mid]` is not a peak:
- If `arr[mid] < arr[mid+1]`, the peak is to the **right** (a monotonic increase continues rightward, and a peak must exist beyond).
- Otherwise, the peak is to the **left** (including at `mid`).

```python
def find_peak(arr: list[int]) -> int:
    """
    Find any peak element in the array.
    A peak is greater than its neighbors.
    
    Time: O(log n) — because we only examine one direction at each step
    Space: O(1)
    """
    if not arr:
        return -1

    left, right = 0, len(arr) - 1

    while left < right:  # careful: < not <=
        mid = left + (right - left) // 2

        if arr[mid] < arr[mid + 1]:
            left = mid + 1  # peak must be to the right
        else:
            right = mid     # mid could be the peak, don't exclude it

    return left  # or right; they converge
```

After termination, `left == right` is the peak index.

### Application 3: Search in Infinite Sorted Array

**Problem**: You have a sorted array of unknown length with a target. Find its index. You can access `arr[i] == target` but bounds are not given.

**Key Insight**: Start with a window of size 1, double it until the target is within the window, then binary search within it.

```python
def search_infinite(arr, target):
    """
    Search in an infinite sorted array.
    arr[i] returns the value at i, or arr[i] == target checks existence.
    Time: O(log n) on the position of target, O(log n) total
    Space: O(1)
    """
    # Narrow down the window containing the target
    left, right = 0, 1
    while arr[right] < target:
        left = right
        right *= 2  # exponential expansion

    # Binary search within [left, right]
    while left <= right:
        mid = left + (right - left) // 2
        mid_val = arr[mid]

        if mid_val == target:
            return mid
        elif mid_val < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

The first phase expands exponentially (O(log N) steps to cover N elements), and the second phase is standard binary search (O(log N)). The total is still O(log N).

### Application 4: Median of Two Sorted Arrays

**Problem**: Given two sorted arrays `nums1` and `nums2`, find the median across both.

**Intuition**: The median splits the combined array into two halves where all elements in the left half are ≤ all elements in the right half. Binary search on the smaller array to find the correct partition point.

```python
def median_of_two_sorted_arrays(nums1: list[int], nums2: list[int]) -> float:
    """
    Find the median of two sorted arrays.
    Time: O(log(min(n1, n2)))
    Space: O(1)
    """
    # Ensure nums1 is the smaller array for efficiency
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1

    n1, n2 = len(nums1), len(nums2)
    left, right = 0, n1  # partition on nums1

    while left <= right:
        partition1 = (left + right) // 2
        partition2 = (n1 + n2 + 1) // 2 - partition1

        # Values at partition boundaries
        max_left1 = nums1[partition1 - 1] if partition1 > 0 else float('-inf')
        min_right1 = nums1[partition1] if partition1 < n1 else float('inf')
        max_left2 = nums2[partition2 - 1] if partition2 > 0 else float('-inf')
        min_right2 = nums2[partition2] if partition2 < n2 else float('inf')

        # Check if partition is correct
        if max_left1 <= min_right2 and max_left2 <= min_right1:
            # Found correct partition
            if (n1 + n2) % 2 == 0:
                return (max(max_left1, max_left2) + min(min_right1, min_right2)) / 2.0
            else:
                return max(max_left1, max_left2)
        elif max_left1 > min_right2:
            right = partition1 - 1  # too far right on nums1, move left
        else:
            left = partition1 + 1   # too far left on nums1, move right
```

This is an O(log(min(n1, n2))) solution — one of the classic Hard problems that is actually a binary search application.

## 7. DevOps Angle

### Searching Sorted Logs by Timestamp

In production environments, logs are typically written in chronological order. Searching for events within a time range in a sorted log file is a binary search use case.

**Scenario**: You have a log file with 10 million entries, each entry starts with an ISO timestamp. You want to find entries between `start_time` and `end_time`.

**Naive approach**: Read all 10M lines sequentially. O(n) time.

**Binary search approach**:
1. Build an index: for every N lines (say every 10,000 lines), record the timestamp of the first line in that block. This is a separate offset file.
2. To find `start_time`, binary search the index to identify the block that likely contains it.
3. Then scan only that block (which may be just 10,000 lines instead of 10,000,000).

This is essentially how `grep -b` and Cassandra/Meatadata indexes work.

**Practical note**: Most production log aggregation systems (ELK, CloudWatch, Loki) provide timestamp-indexed searches. But understanding the binary search mechanism behind them is what lets you optimize custom in-house tooling.

### Finding Config Versions in a Sorted Registry

**Scenario**: Your configuration registry stores configs in sorted order by version tag (semver tags). A deployment system needs to find the exact config version matching a given semver, or the next lower version if an exact match is not available (lower bound semantics).

Binary search handles this perfectly:
- `lower_bound(config_versions, "1.2.3")` — finds the first version ≥ "1.2.3" (the upgrade candidate).
- `upper_bound(config_versions, "1.2.3")` — finds the version just above "1.2.3" (only useful for exact-match checking).

**Implementation sketch**:

```python
import bisect

config_versions = [
    "1.0.0", "1.0.1", "1.1.0", "1.2.0",
    "1.2.3", "1.3.0", "2.0.0", "2.1.0"
]

def find_upgrade_target(current_version: str) -> str:
    """Find the next available version after current_version."""
    idx = bisect.bisect_right(config_versions, current_version)
    if idx < len(config_versions):
        return config_versions[idx]
    raise ValueError(f"No upgrade available beyond {current_version}")

def find_nearest_version(target_version: str) -> str:
    """Find the nearest version at or below target_version."""
    idx = bisect.bisect_left(config_versions, target_version)
    if idx < len(config_versions) and config_versions[idx] == target_version:
        return config_versions[idx]  # exact match
    if idx > 0:
        return config_versions[idx - 1]  # nearest below
    raise ValueError(f"No version at or below {target_version}")
```

### Binary Search on Monotonic Metrics for Auto-Scaling

**Scenario**: You have a service whose response time increases monotonically with load. You want to find the maximum concurrent requests the service can handle while staying under a 500ms p99 SLA.

Test different concurrency levels:
- 100 requests: 200ms p99
- 200 requests: 350ms p99
- 400 requests: 600ms p99 (over SLA)

Response time is monotonic: if 200 concurrent requests yields 350ms, 100 concurrent requests will always be faster (or equal).

Binary search on concurrency:
- Low = 100 (under SLA), High = 400 (over SLA)
- Mid = 250 → test
- If mid stays under 500ms SLA → low = mid
- If mid exceeds 500ms SLA → high = mid
- Continue until you find the max supported concurrency

This uses binary search over the search space of concurrency values — a common pattern in performance engineering and autoscaling logic.

```python
def find_max_concurrency(low: int, high: int, sla_ms: float) -> int:
    """
    Find max concurrent requests that keeps p99 latency under sla_ms.
    Assumes latency is monotonic with concurrency.
    
    Time: O(log n) — where n is the search space
    Space: O(1)
    """
    while low < high:
        mid = low + (high - low + 1) // 2  # round up to avoid infinite loop

        actual_p99 = measure_p99_latency(mid)

        if actual_p99 <= sla_ms:
            low = mid   # we can handle this level, try higher
        else:
            high = mid - 1

    return low

# Usage
max_requests = find_max_concurrency(low=1, high=1000, sla_ms=500)
print(f"Max concurrency under SLA: {max_requests}")
```

This pattern appears in real capacity planning tools, load test result analysis, and autoscaling threshold discovery.

---

*Next: `two-pointer.md` — binary search's partner in solving sorted-array problems.*
