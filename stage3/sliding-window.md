# Sliding Window Patterns

The sliding window technique is a powerful optimization for array/string problems that involve finding subarrays or substrings satisfying certain conditions. Instead of examining every possible subarray in O(n²) time, we slide a window across the data, maintaining just the state needed to answer our question in O(n) time.

## 1. Fixed-Size Sliding Window — Maximum Subarray of Size K

**Problem:** Given an array and a window size k, find the maximum sum of any contiguous subarray of size k.

**Naive approach:** For each of the (n-k+1) starting positions, sum k elements. O(n·k) time.

**Sliding window approach:** We maintain a running sum. When the window slides right by one position, we subtract the leftmost element that exits and add the new element entering. Only O(1) work per slide.

```
Array: [2, 1, 5, 1, 3, 2], k = 3
Window positions:
  [2, 1, 5] → sum = 8
  [_1, 5, 1] → sum = 8 - 2 + 1 = 7
  [__5, 1, 3] → sum = 7 - 1 + 3 = 9   ← max
  [___1, 3, 2] → sum = 9 - 5 + 2 = 6
```

**Implementation:**

```python
def max_subarray_sum_fixed(arr, k):
    if len(arr) < k:
        return None

    window_sum = sum(arr[:k])
    max_sum = window_sum

    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)

    return max_sum
```

**Time complexity:** O(n) — each element is added and subtracted at most once.
**Space complexity:** O(1)

**Variants:**
- Minimum subarray of size k — same pattern, track min instead of max
- All windows at least size k (cumulative) — adjust the loop boundaries
- Subarray with at most k zeros — similar pattern with running count

**Key insight:** The window "slides" — the left boundary moves right when the right boundary moves right. We never revisit elements.

---

## 2. Variable-Size Sliding Window — Longest Substring Without Repeating Characters

**Problem:** Given a string, find the length of the longest substring that contains no duplicate characters.

**Key difference from fixed-size:** We don't know the window size in advance. We expand the right boundary until we hit a duplicate, then contract from the left.

**Algorithm:**
1. Use a hash map to store the last index of each character
2. Expand right boundary, record character's index
3. If current character is already in the window (seen at index >= left boundary), move left boundary to just after the previous occurrence
4. Track maximum length

```
String: "abcabcbb"

Step by step:
  a b c a b c b b
  ↑             → expand, no dup, len=3
  ↑             → 'a' seen at index 0, left=1, len=3
    ↑           → expand, 'b' seen at index 1, left=2, len=3
      ↑         → expand, 'c' seen at index 2, left=3, len=3
        ↑       → expand, 'a' seen at index 0 < left(3), no constraint
        ↑       → expand, 'b' seen at index 1 < left(3), no constraint
        ↑       → expand, 'c' seen at index 2 < left(3), no constraint
          ↑     → expand, 'b' seen at index 4 ≥ left(3), left=5, len=3
            ↑   → expand, 'b' seen at index 5 ≥ left(5), left=6, len=3

Result: "abc" length 3
```

**Implementation:**

```python
def longest_substring_no_repeat(s):
    char_index = {}  # last seen index of each character
    left = 0
    max_len = 0

    for right, char in enumerate(s):
        if char in char_index and char_index[char] >= left:
            left = char_index[char] + 1
        char_index[char] = right
        max_len = max(max_len, right - left + 1)

    return max_len
```

**Time complexity:** O(n) — each character is visited at most twice (once when entering, once when left moves past it)
**Space complexity:** O(min(m, n)) where m is the character set size (O(n) worst case)

**Edge cases:**
- Empty string → return 0
- All same character → "aaaa" → return 1
- All unique → return n
- ASCII vs Unicode — adjust character set assumption

**Related problems:**
- Longest substring with at most k distinct characters
- Longest substring with at most 2 distinct characters
- Minimum window substring (reversed version)

---

## 3. Minimum Window Subsequence

**Problem:** Given strings S and T, find the shortest substring of S that contains T as a subsequence (characters in order, not necessarily contiguous).

**Harder than standard sliding window:** We can't just expand right and contract left greedily — meeting the subsequence constraint requires lookahead.

**Approach 1: Precompute for each position the nearest occurrence of each character to the right.**

```python
def min_window_subsequence(S, T):
    # Build next occurrence table
    # next_pos[i][c] = next index >= i where character c appears

    # For each starting position in S, greedily find shortest window
    # If we can match all of T from position i, record length

    # This is O(|S| * |T| * alphabet) or O(|S| * alphabet) with preprocessing
```

**Approach 2: Two-pointer with dynamic programming**

```python
def min_window_subsequence(S, T):
    """
    Find minimum window of S that has T as a subsequence.
    Returns the substring (not length).
    """
    n, m = len(S), len(T)
    if m > n:
        return ""

    # For each position in S, find shortest window starting there
    result = None

    for i in range(n):
        # Try to match T starting from position i in S
        t_idx = 0
        window_end = -1

        for j in range(i, n):
            if t_idx < m and S[j] == T[t_idx]:
                t_idx += 1
                if t_idx == m:
                    window_end = j
                    break

        if t_idx == m:
            window = S[i:window_end + 1]
            if result is None or len(window) < len(result):
                result = window

    return result if result else ""
```

**Step-by-step example:**

```
S = "abcdebdde", T = "bde"

Starting at i=0 ("abcdebdde"):
  S[1]='b' matches T[0]='b'
  S[2]='c' matches T[1]='c'? No, need 'd'...
  Actually T = "bde", so:
  S[1]='b' → matches T[0]='b'
  Continue matching T[1]='d': find S[3]='d' → matches
  Continue matching T[2]='e': find S[4]='e' → matches
  Window = "bcde" (len 4)

Starting at i=1 ("bcdebdde"):
  S[1]='b' → T[0]='b' ✓
  S[4]='e' → T[1]='d'? No
  S[5]='b' → T[1]='d'? No
  S[6]='d' → T[1]='d' ✓
  S[7]='d' → T[2]='e'? No
  Can't complete T

Starting at i=2 ("cdebdde"):
  S[4]='e' → T[0]='b'? No
  Never finds 'b'...

Starting at i=3 ("debdde"):
  S[4]='d' → T[0]='b'? No
  ...

Starting at i=5 ("bdde"):
  S[5]='b' → T[0]='b' ✓
  S[6]='d' → T[1]='d' ✓
  S[7]='d' → T[2]='e'? No, continue...
  S[8] out of bounds

Starting at i=6 ("dde"):
  S[6]='d' → T[0]='b'? No
  ...

Result: "bcde" (length 4) — but wait, "bdde" contains "bde" as subsequence? NO, "bdde" is b-d-d-e, no 'c' needed... T="bde", window "bdde": b at 0, d at 1, e at 3 → "bde" is subsequence. Length 4.
Wait let me redo: S = "abcdebdde", T = "bde"
Window candidates:
- i=1: "bcdebdde", try to match "bde" — b at pos1, d at pos4, e at pos4? No e is at pos4... wait pos1=b, pos4=d, pos4=e? S[4]='e', so yes "bde" → "bcde" (len 4)
- i=3: "debdde", can't match 'b'
- i=5: "bdde", b at 0, d at 1, e at 3 → "bdde" (len 4) — same length!

But correct answer is "bdde" — wait is "bdde" shorter? It's the same length. Actually "cde" is len 3... no, "cde" doesn't have 'b' at start.

Correct answer is "bdde" (i=5, j=8) length 4.
```

**Time complexity:** O(n·m) — for each starting position, we scan until we match T.

**Optimization:** If we preprocess T to find character positions, we can skip ahead more efficiently. But the naive version is already acceptable for interviews.

**Variants:**
- Minimum window that contains all characters of T (not subsequence, but superset)
- Minimum window that is a permutation of T
- Maximum window subsequence problem (find largest window satisfying some subsequence property)

---

## 4. DevOps Angle — Rolling Window for Metrics, Rate Limiting, Log Aggregation

### Rolling Window Metrics

In production systems, we need to compute metrics over recent time windows — request rates, error rates, latency percentiles. A sliding window lets us maintain these incrementally.

**Request rate over last 60 seconds:**

```python
from collections import deque
from time import time

class RollingRateCounter:
    def __init__(self, window_seconds=60):
        self.window = window_seconds
        self.events = deque()  # timestamps of events

    def record(self):
        now = time()
        self.events.append(now)

    def count(self):
        cutoff = time() - self.window
        while self.events and self.events[0] < cutoff:
            self.events.popleft()
        return len(self.events)

    def rate(self):
        """Events per second over the window"""
        count = self.count()
        return count / self.window
```

**Percentile tracking with reservoir sampling:**

```python
import random

class ReservoirPercentile:
    """Track percentiles for streaming data without storing all values"""
    def __init__(self, capacity=1000):
        self.reservoir = []
        self.capacity = capacity
        self.count = 0

    def add(self, value):
        self.count += 1
        if len(self.reservoir) < self.capacity:
            self.reservoir.append(value)
        else:
            # Randomly replace with probability capacity/count
            if random.random() < self.capacity / self.count:
                idx = random.randint(0, self.capacity - 1)
                self.reservoir[idx] = value

    def percentile(self, p):
        if not self.reservoir:
            return None
        sorted_vals = sorted(self.reservoir)
        idx = int(len(sorted_vals) * p / 100)
        return sorted_vals[min(idx, len(sorted_vals) - 1)]
```

### Rate Limiting

**Sliding window rate limiter:** More accurate than fixed window, prevents traffic bursts at window boundaries.

```python
from collections import deque
from time import time

class SlidingWindowRateLimiter:
    """Token bucket with sliding window for smoother rate limiting"""
    def __init__(self, max_requests, window_seconds):
        self.max_requests = max_requests
        self.window_seconds = window_seconds
        self.requests = deque()  # timestamps of requests

    def allow_request(self):
        now = time()
        cutoff = now - self.window_seconds

        # Remove expired timestamps
        while self.requests and self.requests[0] < cutoff:
            self.requests.popleft()

        if len(self.requests) < self.max_requests:
            self.requests.append(now)
            return True
        return False

    def retry_after(self):
        """Seconds until next request is allowed"""
        if len(self.requests) < self.max_requests:
            return 0
        oldest = self.requests[0]
        return max(0, oldest + self.window_seconds - time())
```

**Problems with naive sliding window:**
- Synchronization across multiple servers
- Memory grows with request count
- Clock skew between servers

**Distributed sliding window:** Use Redis sorted sets with timestamps as scores.

```python
import redis
import time

def sliding_window_rate_limit_redis(
    redis_client,
    key,
    max_requests,
    window_seconds
):
    now = time.time()
    window_start = now - window_seconds

    pipe = redis_client.pipeline()
    # Remove old entries outside the window
    pipe.zremrangebyscore(key, 0, window_start)
    # Count requests in current window
    pipe.zcard(key)
    pipe.execute()

    current_count = redis_client.zcard(key)

    if current_count < max_requests:
        # Add this request
        redis_client.zadd(key, {str(now): now})
        # Set expiry on the key
        redis_client.expire(key, window_seconds + 1)
        return True
    return False
```

### Log Aggregation with Sliding Window

**Processing recent logs for anomaly detection:**

```python
from collections import deque
from datetime import datetime, timedelta

class SlidingWindowLogAggregator:
    """Aggregate logs over a rolling time window"""
    def __init__(self, window_minutes=5):
        self.window_minutes = window_minutes
        self.logs = deque()  # (timestamp, log_entry) tuples

    def add_log(self, entry):
        now = datetime.now()
        self.logs.append((now, entry))
        self._evict_old()

    def _evict_old(self):
        cutoff = datetime.now() - timedelta(minutes=self.window_minutes)
        while self.logs and self.logs[0][0] < cutoff:
            self.logs.popleft()

    def error_rate(self):
        self._evict_old()
        if not self.logs:
            return 0.0
        errors = sum(1 for _, entry in self.logs if 'ERROR' in entry)
        return errors / len(self.logs)

    def unique_ips(self):
        self._evict_old()
        return len(set(entry.get('ip') for _, entry in self.logs))

    def get_logs(self):
        self._evict_old()
        return [entry for _, entry in self.logs]
```

**Real-world consideration:** For high-throughput systems, don't store individual log entries — aggregate counts by type/error code/minute instead. The sliding window becomes a ring buffer of counters.

```python
from collections import defaultdict

class RingBufferAggregator:
    """
    Time-based ring buffer for high-throughput metric aggregation.
    Only stores aggregated counts, not individual events.
    """
    def __init__(self, slot_count=60, slot_duration_seconds=1):
        self.slot_count = slot_count
        self.slot_duration = slot_duration_seconds
        self.slots = [defaultdict(int) for _ in range(slot_count)]
        self.timestamps = [None] * slot_count
        self.current_slot = 0

    def _get_slot_index(self, timestamp=None):
        if timestamp is None:
            timestamp = time.time()
        return int(timestamp / self.slot_duration) % self.slot_count

    def record(self, metric_name, value=1):
        now = time.time()
        slot_idx = self._get_slot_index(now)

        # Reset slots if we've wrapped around
        if self.timestamps[slot_idx] != self._get_slot_index(now):
            self.slots[slot_idx] = defaultdict(int)
            self.timestamps[slot_idx] = self._get_slot_index(now)

        self.slots[slot_idx][metric_name] += value

    def aggregate(self, metric_name, window_seconds=None):
        if window_seconds is None:
            window_seconds = self.slot_count * self.slot_duration

        total = 0
        now = time.time()
        cutoff = now - window_seconds

        for i in range(self.slot_count):
            slot_time = self.timestamps[i] * self.slot_duration if self.timestamps[i] else 0
            if slot_time >= cutoff:
                total += self.slots[i].get(metric_name, 0)

        return total

    def rate(self, metric_name, window_seconds=None):
        if window_seconds is None:
            window_seconds = self.slot_count * self.slot_duration
        count = self.aggregate(metric_name, window_seconds)
        return count / window_seconds
```

### Prometheus-style Metrics with Sliding Windows

Prometheus uses exponential histograms with sliding windows for latency tracking. The concept maps directly to sliding window techniques.

```python
class ExponentialHistogram:
    """
    Approximate percentile tracking using exponential buckets.
    Each bucket covers a range of latencies, we slide windows over time.
    """
    def __init__(self, num_buckets=10, growth_factor=1.5):
        self.num_buckets = num_buckets
        self.growth_factor = growth_factor
        # Each bucket has deque of (timestamp, count) for sliding window
        self.buckets = [deque() for _ in range(num_buckets)]

    def observe(self, value):
        bucket_idx = self._get_bucket(value)
        now = time.time()
        self.buckets[bucket_idx].append((now, 1))

    def _get_bucket(self, value):
        # Find bucket covering this value
        for i in range(self.num_buckets):
            if value < self.growth_factor ** (i + 1):
                return i
        return self.num_buckets - 1

    def query_percentile(self, percentile):
        all_values = []
        now = time.time()
        for bucket in self.buckets:
            for timestamp, count in bucket:
                # Weight by count (aggregate multiple observations)
                all_values.extend([timestamp] * count)
        if not all_values:
            return 0
        all_values.sort()
        idx = int(len(all_values) * percentile / 100)
        return all_values[min(idx, len(all_values) - 1)]
```

---

## 5. Code: Deque-Based Sliding Window for O(1) Maximum

**Problem:** Given an array and window size k, find the maximum in every window as it slides. O(n) time and O(k) space.

**Key insight:** The deque stores indices (not values). The deque is monotonically decreasing — the front always has the maximum for the current window.

**Why it works:**
1. Elements smaller than the current element can never be the maximum while current element is in the window (they're to the left and smaller)
2. We remove elements from the back when they're smaller than the new element
3. We remove elements from the front when they're outside the window
4. The front is always the maximum

```python
from collections import deque

def max_sliding_window(arr, k):
    """
    Find maximum in every sliding window of size k.

    Args:
        arr: Input array
        k: Window size

    Returns:
        List of maximums for each window position
    """
    if not arr or k <= 0:
        return []

    result = []
    dq = deque()  # Stores indices, arr[dq[0]] is current window max

    for i, value in enumerate(arr):
        # Remove indices outside the current window
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Remove indices of elements smaller than current
        # (they can never be the maximum while current element exists)
        while dq and arr[dq[-1]] < value:
            dq.pop()

        # Add current element's index
        dq.append(i)

        # Record maximum once we've processed at least k elements
        if i >= k - 1:
            result.append(arr[dq[0]])

    return result
```

**Step-by-step trace:**

```
arr = [1, 3, -1, -3, 5, 3, 6, 7], k = 3

i=0, val=1:
  dq = [] → after: dq=[0] (index 0)
  i < k-1, no output

i=1, val=3:
  dq=[0] → arr[0]=1 < 3, pop 0 → dq=[]
  dq=[] → append 1 → dq=[1]
  i < k-1, no output

i=2, val=-1:
  dq=[1] → arr[1]=3 >= -1, keep
  dq=[1] → append 2 → dq=[1,2]
  i >= k-1 → result.append(arr[1]=3) → [3]

i=3, val=-3:
  dq=[1,2] → dq[0]=1 >= 3-3+1=1? Yes, in window
  arr[1]=3 > -3, don't pop
  dq=[1,2] → append 3 → dq=[1,2,3]
  result.append(arr[1]=3) → [3,3]

i=4, val=5:
  dq=[1,2,3] → dq[0]=1 < 4-3+1=2? Yes, pop 1 → dq=[2,3]
  dq=[2,3] → arr[3]=-3 < 5, pop 3 → dq=[2]
  dq=[2] → arr[2]=-1 < 5, pop 2 → dq=[]
  dq=[] → append 4 → dq=[4]
  result.append(arr[4]=5) → [3,3,5]

i=5, val=3:
  dq=[4] → dq[0]=4 < 5-3+1=3? No, in window
  arr[4]=5 > 3, don't pop
  dq=[4] → append 5 → dq=[4,5]
  result.append(arr[4]=5) → [3,3,5,5]

i=6, val=6:
  dq=[4,5] → dq[0]=4 < 6-3+1=4? No, in window
  arr[5]=3 < 6, pop 5 → dq=[4]
  arr[4]=5 < 6, pop 4 → dq=[]
  dq=[] → append 6 → dq=[6]
  result.append(arr[6]=6) → [3,3,5,5,6]

i=7, val=7:
  dq=[6] → dq[0]=6 < 7-3+1=5? No, in window
  arr[6]=6 < 7, pop 6 → dq=[]
  dq=[] → append 7 → dq=[7]
  result.append(arr[7]=7) → [3,3,5,5,6,7]

Final: [3, 3, 5, 5, 6, 7]
```

**Complexity analysis:**
- Each element is pushed and popped at most once → O(n) total
- Deque holds at most k elements → O(k) space

**Variants:**

Minimum in sliding window — same algorithm but pop from back when `arr[dq[-1]] > value` (monotonically increasing deque).

```python
def min_sliding_window(arr, k):
    dq = deque()
    result = []

    for i, value in enumerate(arr):
        while dq and dq[0] < i - k + 1:
            dq.popleft()
        while dq and arr[dq[-1]] > value:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            result.append(arr[dq[0]])

    return result
```

**Application: Maximum of all subarrays of size k (LeetCode 239)**

This pattern extends naturally to:
- Subarray product less than k
- Count of elements greater than current in window (next greater element per window)
- Sliding window median

**Connection to monotonic queue:** This deque-based approach is a classic monotonic queue, useful in many sliding window problems where you need min/max.

---

## Summary: When to Use Sliding Window

| Problem Type | Window Size | Key Technique |
|---|---|---|
| Max/min subarray of size k | Fixed | O(1) update with queue or deque |
| Longest substring without repeat | Variable | Expand right, contract left on constraint violation |
| Minimum window subsequence | Variable | Preprocess or scan for each start position |
| Sum less than k | Variable | Expand right, contract while sum exceeds k |
| Count of subarrays with at most k distinct | Variable | Track distinct count, expand/contract |

**Template:**

```python
def sliding_window_template(arr, k=None):
    left = 0
    result = []
    # For variable-size: expand right, check constraint, contract left
    # For fixed-size: right pointer drives, left = right - k + 1
    for right in range(len(arr)):
        # Expand: process arr[right]
        # Check: if constraint violated
        while constraint_violated and left <= right:
            # Contract from left
            left += 1
        # Record result (window is valid)
        result.append(current_state())
    return result
```

The sliding window technique reduces quadratic brute-force solutions to linear time by eliminating redundant work — we never move the left boundary backward, and each element enters and exits the window at most once.