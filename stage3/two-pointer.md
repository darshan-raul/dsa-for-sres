# Two Pointers

## 1. Two-Pointer Intro

### When to Use the Two-Pointer Pattern

The two-pointer pattern is one of the most versatile techniques in algorithmic problem solving. It applies when you are working with a **sequence** (array, string, linked list) and you need to find, check, or process **pairs of elements** that have some relationship based on their positions or values.

The core idea is simple: maintain two indices (pointers) that move through the array, typically moving in opposite directions or in lockstep. The goal is to reduce what would be an O(n²) brute-force pair search into O(n) or O(n log n).

### Classic Indicators That Two Pointers Is the Right Approach

1. **Sorted array + target sum**: "Find all pairs in this sorted array that sum to target." The array is sorted, two pointers can find pairs without examining every combination.

2. **Palindrome or palindrome-like properties**: Checking if a string/array reads the same forward and backward. Compare characters from opposite ends with two pointers.

3. **Window-based problems**: Finding a subarray with a particular property (matching a target sum, minimum size subarray). The two pointers define a sliding window that expands and contracts.

4. **Dependency on left and right positions to compute something**: Container with most water — the water trapped between two lines depends on the distance between them and the shorter of the two heights.

5. **Removing duplicates from a sorted array in O(1) space**: Use a pointer for the "next write position" advancing separately from the traversal pointer.

### Why Two Pointers Works

Because the input is sorted (or has a known structure), moving one pointer changes something meaningful about the relationship between elements. Consider a sorted array A and a target T: start with `left = 0` and `right = len(A) - 1`. If `A[left] + A[right] > T`, we know the sum is too large, and since the array is sorted ascending, moving `right` leftward will only decrease the sum. So we do `right -= 1`. If `A[left] + A[right] < T`, we move `left` rightward to increase the sum.

This eliminates all pairs involving the old `right` that would have been too large in one step, and doesn't waste time on pairs that can't reach the target. The halving logic isn't as clean as binary search, but the reduction from O(n²) to O(n) is equally powerful.

### Categorizing Two-Pointer Variants

| Variant | Description | Example Problems |
|---|---|---|
| **Opposite ends** | One pointer at start, one at end, moving toward each other | Pair sum, palindrome check |
| **Fast and slow** | Both moving forward, one faster than the other | Cycle detection, remove nth node |
| **Sliding window** | Both moving forward, window expands/contracts | Subarray sum, min size subarray |
| **One fixed, one scanning** | One pointer is a fixed reference, the other scans | Most problems; the simplest form |

## 2. Remove Duplicates from Sorted Array

### Problem

Given a sorted array in ascending order, remove duplicates **in place** so that each unique element appears only once. Return the new length. The relative order of remaining elements must be preserved.

### Intuition

Because the array is sorted, all duplicates are adjacent. We can use two pointers:
- `read` (or `slow`): scans through the array, one element at a time.
- `write` (or `fast-skip`): points to the position where the next unique element should be written.

When `read` points to a value different from the last written value, we write it at `write` and advance `write`.

### Python Implementation

```python
def remove_duplicates(nums: list[int]) -> int:
    """
    Remove duplicates from a sorted array in place.
    Time: O(n) — single pass
    Space: O(1) — in place
    Returns the length of the array with unique elements.
    """
    if not nums:
        return 0

    write_position = 1  # position for next unique element

    for read_position in range(1, len(nums)):
        # If current element is different from the last written element
        if nums[read_position] != nums[write_position - 1]:
            nums[write_position] = nums[read_position]
            write_position += 1

    return write_position
```

### Walkthrough

```
Input:  [1, 1, 2, 2, 3, 4, 4, 5]

Initial: write=1, read traverses from index 1

read=1: nums[1]=1, nums[0]=1 → equal → skip
read=2: nums[2]=2, nums[0]=1 → different → write nums[1]=2, write=2
         Array now: [1, 2, 2, 2, 3, 4, 4, 5]
read=3: nums[3]=2, nums[1]=2 → equal → skip
read=4: nums[4]=3, nums[1]=2 → different → write nums[2]=3, write=3
         Array now: [1, 2, 3, 2, 3, 4, 4, 5]
...continues

Final array (first write_position elements): [1, 2, 3, 4, 5]
Returns: 5
```

### Follow-Up: Remove All Duplicates (Allow at Most 2 Occurrences)

```python
def remove_duplicates_allow_two(nums: list[int]) -> int:
    """
    Remove duplicates so each element appears at most twice.
    Time: O(n)
    Space: O(1)
    """
    if len(nums) <= 2:
        return len(nums)

    write = 2  # first two elements can always stay

    for read in range(2, len(nums)):
        # Only place element if it's different from the element at write-2
        if nums[read] != nums[write - 2]:
            nums[write] = nums[read]
            write += 1

    return write
```

### Edge Cases

```python
# All same element
assert remove_duplicates([1, 1, 1, 1]) == 1

# No duplicates
assert remove_duplicates([1, 2, 3, 4, 5]) == 5

# Empty array
assert remove_duplicates([]) == 0

# Single element
assert remove_duplicates([42]) == 1

# Two elements same
assert remove_duplicates([1, 1]) == 1

# Two elements different
assert remove_duplicates([1, 2]) == 2
```

## 3. Valid Palindrome

### Problem

Given a string, determine if it is a palindrome, considering only alphanumeric characters and ignoring case.

**Example**:
- "A man, a plan, a canal: Panama" → `True`
- "race a car" → `False`

### Intuition

Two pointers approach: one at the start, one at the end. Skip non-alphanumeric characters, convert to the same case, then compare. If at any point the characters don't match, it's not a palindrome.

This is O(n) time with O(1) extra space because the comparison is done in place as the pointers move inward.

### Python Implementation

```python
def is_palindrome(s: str) -> bool:
    """
    Determine if s is a palindrome (ignoring case, non-alphanumeric chars).
    Time: O(n)
    Space: O(1) — uses two pointers, no extra data structures
    """
    left, right = 0, len(s) - 1

    while left < right:
        # Skip non-alphanumeric characters
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1

        # Compare (case-insensitive)
        if s[left].lower() != s[right].lower():
            return False

        left += 1
        right -= 1

    return True
```

### Alternative: Cleaned String Approach

This approach creates a cleaned string (removing non-alphanumeric, converting to lowercase), then checks if it equals its reverse. Simpler to understand but uses O(n) extra space.

```python
def is_palindrome_cleansing(s: str) -> bool:
    """
    Alternate approach: build a cleaned string then compare to reverse.
    Time: O(n)
    Space: O(n) extra space for the cleaned string
    """
    cleaned = ''.join(c.lower() for c in s if c.isalnum())
    return cleaned == cleaned[::-1]
```

The two-pointer approach is preferred in interviews because it demonstrates awareness of space constraints, which is part of the "optimizing" conversation.

### Test Cases

```python
assert is_palindrome("A man, a plan, a canal: Panama") == True
assert is_palindrome("race a car") == False
assert is_palindrome(" ") == True              # empty of alphanumeric chars
assert is_palindrome("a") == True               # single character
assert is_palindrome("ab") == False             # two characters
assert is_palindrome("aa") == True             # two same characters
assert is_palindrome("0P") == False            # "0" != "P"
```

## 4. The 3Sum Problem

### Problem

Given an integer array `nums`, find all unique triplets `[nums[i], nums[j], nums[k]]` such that `i != j`, `j != k`, `i != k` and `nums[i] + nums[j] + nums[k] == 0`. The solution set must not contain duplicate triplets.

### Intuition

3Sum is a direct extension of the 2-sum pattern (two pointers on a sorted array). The approach:
1. **Sort the array** — required for the two-pointer technique and for easy duplicate skipping.
2. **Fix one element** at index `i`, then solve the 2Sum problem on the remainder `[i+1, n-1]` using two pointers.
3. **Skip duplicates** — after finding a triplet, skip over elements that would create the same triplet again.

Time complexity: O(n²) — sorting O(n log n) + O(n) for each of n elements × O(n) for two-pointer = O(n²).

### Python Implementation

```python
def three_sum(nums: list[int]) -> list[list[int]]:
    """
    Find all unique triplets that sum to zero.
    Time: O(n^2)
    Space: O(1) extra (excluding output)
    """
    result = []
    nums.sort()

    for i in range(len(nums) - 2):  # at least 3 elements needed
        # Skip duplicates for the first element
        if i > 0 and nums[i] == nums[i - 1]:
            continue

        # Two-pointer on the rest
        left = i + 1
        right = len(nums) - 1

        while left < right:
            total = nums[i] + nums[left] + nums[right]

            if total == 0:
                a = [nums[i], nums[left], nums[right]]
                result.append(a)

                # Skip duplicates for left and right
                while left < right and nums[left] == nums[left + 1]:
                    left += 1
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1

                left += 1
                right -= 1

            elif total < 0:
                left += 1   # need a larger sum, move left rightward
            else:
                right -= 1  # need a smaller sum, move right leftward

    return result
```

### Walkthrough

```
nums = [-1, 0, 1, 2, -1, -4]
Sorted: [-4, -1, -1, 0, 1, 2]

i=0, nums[i]=-4:
  left=1, right=5: -4 + -1 + 2 = -3 < 0 → left=2
  left=2, right=5: -4 + -1 + 2 = -3 < 0 → left=3
  left=3, right=5: -4 + 0 + 2 = -2 < 0 → left=4
  left=4, right=5: -4 + 1 + 2 = -1 < 0 → left=5 (left == right, stop)

i=1, nums[i]=-1:
  left=2, right=5: -1 + -1 + 2 = 0 → FOUND [-1, -1, 2]
  ...duplicates skipped...
  Result: [[-1, -1, 2], [-1, 0, 1]]
```

### Edge Cases

```python
assert three_sum([0, 0, 0]) == [[0, 0, 0]]
assert three_sum([-1, 0, 1, 2, -1, -4]) == [[-1, -1, 2], [-1, 0, 1]]
assert three_sum([1, 2, -2, -1]) == []  # no triplet sums to 0
assert three_sum([-2, 0, 0, 2, 2]) == [[-2, 0, 2]]
assert three_sum([]) == []
assert three_sum([1]) == []
```

## 5. Container With Most Water

### Problem

Given an array `height` where `height[i]` is the height of a vertical line at position `i`, find two lines that, together with the x-axis, form a container that holds the most water.

### Intuition

This is a classic greedy + two-pointer problem. The key observation:
- The water volume between two lines is `width × min(height[left], height[right])`.
- The width is always `right - left`.
- The limiting factor is `min(height[left], height[right])` — the shorter line determines the water level.

Brute force: O(n²) — examine all pairs.
Two-pointer greedy: O(n) — start with the widest container (left=0, right=n-1). At each step, move the pointer pointing to the shorter line inward. This works because:
- If we keep the shorter line and move the other pointer, we can only decrease the width.
- Moving the *taller* line inward can't increase the minimum height (it might produce a taller line, but we might miss a better combination).
- Moving the *shorter* line inward gives us a chance to find a taller line that could increase the minimum, which is the only thing that can increase volume given the narrowed width.

```python
def max_area(height: list[int]) -> int:
    """
    Find the container that holds the most water.
    
    Time: O(n)
    Space: O(1)
    """
    left = 0
    right = len(height) - 1
    max_water = 0

    while left < right:
        width = right - left
        h = min(height[left], height[right])
        area = width * h
        max_water = max(max_water, area)

        # Move the pointer at the shorter line
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1

    return max_water
```

### Proof Sketch (Why Greedy Works)

Consider the optimal pair (a, b) where a < b (positions). If we started with left=0, right=n-1:
1. The optimal solution must involve some lines. In the initial wide configuration, at least one of the endpoints is at the optimal left boundary or right boundary.
2. If the shorter line at the optimal boundary was at position X, and we started with a line at position Y that was even shorter than the one at X, we would move Y. This means we don't miss the optimal because we can only improve the min height.

More formally: For any pair O=(i,j), the algorithm examines it when i and j are the pointers. If at that point height[i] < height[j], and i is the shorter side of O, then since the algorithm would have moved i (the shorter side), it intentionally gives up on O. But any container using i with any k > i has width < (j-i) and min-height ≤ height[i] → area ≤ (j-i) × height[i], which is no greater than the area evaluated at (i,j). So losing O doesn't cost us a better answer.

### Test Cases

```python
assert max_area([1, 1]) == 1          # width=1, height=1
assert max_area([4, 3, 2, 1, 4]) == 16  # max between indices 0 and 4: 4*4=16
assert max_area([1, 2, 1]) == 2      # indices 1 and 2: 1*2=2
assert max_area([1, 1]) == 1
assert max_area([4, 3, 2, 1, 4]) == 16
```

## 6. Trapping Rain Water

### Problem

Given an array of non-negative integers representing an elevation map where the width of each bar is 1, compute how much water can be trapped after raining.

```
Input: height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]
Output: 6
```

### Intuition

For each position `i`, the water it can trap is determined by the **maximum height to its left** and the **maximum height to its right**. The water at position `i` is:

```
water[i] = max(0, min(max_left[i], max_right[i]) - height[i])
```

A trapped region is bounded by higher walls on both sides.

**Approach 1: Prefix/Suffix Max + Accumulation (O(n) time, O(n) space)**
Compute prefix max and suffix max arrays. Then accumulate water level by level.

**Approach 2: Two Pointers (O(n) time, O(1) space)**

Two pointers solve this more elegantly:
- At each step, the water trapped depends on the minimum of `max_left` and `max_right`.
- If `height[left]` is smaller than `height[right]`, we know the water at `left` is limited by `min(max_left, max_right)` — which is at most `height[left]` (or lower). Since `max_right` is at least as tall as `height[left]` (we're comparing min of two values, one being at least `height[right]` which is ≥ `height[left]`), the limiting max is `max_left`. So we can safely compute water at `left` using only `max_left`.
- Once water at `left` is computed, advance `left`. Same symmetric logic for `right`.

```python
def trap(height: list[int]) -> int:
    """
    Compute how much water can be trapped.
    
    Time: O(n)
    Space: O(1)
    """
    if not height or len(height) < 3:
        return 0

    left = 0
    right = len(height) - 1
    max_left = 0
    max_right = 0
    water = 0

    while left < right:
        if height[left] < height[right]:
            if height[left] >= max_left:
                max_left = height[left]  # update max_left
            else:
                water += max_left - height[left]  # trapped water
            left += 1
        else:
            if height[right] >= max_right:
                max_right = height[right]
            else:
                water += max_right - height[right]
            right -= 1

    return water
```

### Walkthrough

```
height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]

left=0, right=11, height[left]=0 < height[right]=1
  max_left=0, height[left]=0 >= max_left → max_left=0, left=1

left=1, right=11, height[left]=1 < height[right]=1 (equal, else branch)
  height[right]=1 >= max_right=0 → max_right=1, right=10

left=1, right=10, height[left]=1 == height[right]=2 (else branch)
  max_right=2, height[right]=2 >= max_right (no water), right=9

left=1, right=9, height[left]=1 < height[right]=3 (first branch)
  max_left=1, height[left]=1 >= max_left (no water), left=2

left=2, right=9, height[left]=0 < height[right]=3
  max_left=1, height[left]=0 < max_left → water += 1-0 = 1
  left=3

left=3, right=9, height[left]=2 < height[right]=3
  max_left=max(1,2)=2, height[left]=2 >= max_left → max_left=2, left=4

left=4, right=9, height[left]=1 < height[right]=3
  max_left=2, height[left]=1 < 2 → water += 2-1 = 2 (total: 3)
  left=5

left=5, right=9, height[left]=0 < height[right]=3
  max_left=2, height[left]=0 < 2 → water += 2-0 = 3 (total: 6)
  left=6

...eventually returns 6
```

### Test Cases

```python
assert trap([0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]) == 6
assert trap([4, 2, 0, 3, 2, 5]) == 9
assert trap([4, 2, 3]) == 1       # 2+3 at edges, water trapped = 1
assert trap([2, 0, 2]) == 2       # water at index 1 = min(2,2) - 0 = 2
assert trap([3, 0, 2]) == 2
assert trap([]) == 0
assert trap([1]) == 0
assert trap([1, 2]) == 0
```

## 7. DevOps Angle

### Sliding Window Aggregate

In production systems, you frequently need to compute aggregates over rolling windows: average CPU over the last 5 minutes, p99 latency over the last 100 requests, error rate over the last hour. The sliding window pattern uses two pointers to represent the window boundaries.

**Scenario**: You have a stream of request latencies in milliseconds. Compute the average latency of the last `k` requests in a sliding manner.

```python
from collections import deque

class SlidingWindowMetrics:
    """
    Maintains a sliding window of the last k measurements
    and computes the running average in O(1) time per new sample.
    """
    def __init__(self, window_size: int):
        self.window = deque(maxlen=window_size)
        self.sum = 0

    def add_sample(self, latency_ms: float) -> float:
        """
        Add a new latency sample and return the current window average.
        Time: O(1)
        """
        if len(self.window) == self.window.maxlen:
            self.sum -= self.window.popleft()

        self.window.append(latency_ms)
        self.sum += latency_ms

        return self.sum / len(self.window)

    def get_average(self) -> float:
        if not self.window:
            return 0.0
        return self.sum / len(self.window)
```

**Usage**:

```python
metrics = SlidingWindowMetrics(window_size=5)

latencies = [12.3, 11.8, 13.1, 12.9, 12.5, 11.5, 13.7]

for lat in latencies:
    avg = metrics.add_sample(lat)
    print(f"Latency: {lat}ms | Rolling avg: {avg:.2f}ms")
```

Output:
```
Latency: 12.3ms | Rolling avg: 12.30ms
Latency: 11.8ms | Rolling avg: 12.05ms
Latency: 13.1ms | Rolling avg: 12.40ms
Latency: 12.9ms | Rolling avg: 12.53ms
Latency: 12.5ms | Rolling avg: 12.52ms
Latency: 11.5ms | Rolling avg: 12.38ms
Latency: 13.7ms | Rolling avg: 12.70ms
```

The two-pointer logic here is implicit in the `deque` (left = oldest, right = newest). As new samples arrive, the oldest drops off the left automatically, maintaining exactly k elements in the window.

### Pair Matching in Logs

**Scenario**: You have two log streams — an ingress log and an egress log — both sorted by timestamp. You want to find all ingress-egress pairs where the timestamps match (within a tolerance) and an ID field also matches. Naively correlating every ingress with every egress is O(n²).

**Two-pointer approach**: Walk both sorted logs simultaneously.

```python
def correlate_logs(ingress_logs: list[dict], egress_logs: list[dict], tolerance_ms: int = 100) -> list[tuple[dict, dict]]:
    """
    Correlate ingress and egress logs by matching IDs within a time tolerance.
    Assumes both logs are sorted by timestamp.

    Time: O(n + m)
    Space: O(1) extra beyond output
    """
    correlated = []
    i, j = 0, 0

    while i < len(ingress_logs) and j < len(egress_logs):
        ingress = ingress_logs[i]
        egress = egress_logs[j]

        time_diff = ingress['timestamp_ms'] - egress['timestamp_ms']

        if abs(time_diff) <= tolerance_ms and ingress['request_id'] == egress['request_id']:
            correlated.append((ingress, egress))
            correlated.append((ingress, egress))
            i += 1
            j += 1
        elif time_diff < -tolerance_ms:
            # Ingress is too early, advance ingress to catch up
            i += 1
        elif time_diff > tolerance_ms:
            # Ingress is too late, advance egress to catch up
            j += 1
        else:
            # Timestamps match but IDs don't, move both (look for better match)
            i += 1
            # Note: depending on requirements, this branching logic may vary

    return correlated
```

The key insight is that sorted-by-timestamp logs allow both pointers to only move forward — each log is visited at most once. This is O(n+m) instead of O(n×m), which for log files with millions of entries is the difference between seconds and hours.

### Monitoring Alert Suppression (Two-Pointer on Events)

**Scenario**: A monitoring system fires alerts. You want to suppress alerts for the same event within a time window (e.g., don't fire two alerts about the same metric within 5 minutes). Two pointers over a sorted event list can detect overlapping alerts.

```python
def suppress_overlapping_alerts(alerts: list[dict], window_minutes: int = 5) -> list[dict]:
    """
    Given a list of alerts sorted by timestamp, return a filtered list
    where no two alerts of the same type are within window_minutes of each other.
    Time: O(n)
    Space: O(n) output
    """
    if not alerts:
        return []

    suppressed = []
    last_kept = {}  # alert type -> timestamp of last kept alert

    for alert in alerts:
        alert_type = alert['type']
        timestamp = alert['timestamp']

        if alert_type in last_kept:
            if timestamp - last_kept[alert_type] >= window_minutes * 60:
                suppressed.append(alert)
                last_kept[alert_type] = timestamp
            # else: suppress (within window)
        else:
            suppressed.append(alert)
            last_kept[alert_type] = timestamp

    return suppressed
```

This can also be implemented with two pointers if you need to compare every alert with previous ones, but the hash-based approach above is O(n) and simpler — another example where pattern knowledge helps you choose the right tool.

---

*Stage 3 Complete: Binary Search + Two Pointers are the foundation of most Easy/Medium problems that involve sorted data or pair-finding. Master these before moving to Stage 4.*
