# Logarithm Fundamentals for DSA

## 1. What is a Logarithm?

A logarithm is the inverse operation of exponentiation. If you have:

```
2³ = 8
```

Then the logarithm tells you what exponent was used:

```
log₂(8) = 3
```

The notation `log₂(8) = 3` reads as "log base 2 of 8 equals 3."

In general terms:
- `log_b(x) = y` means `b^y = x`
- `b` is the base
- `y` is the exponent
- `x` is the result

The logarithm answers the question: **"To what power must we raise b to get x?"**

### Why Logarithms Matter in DSA

Logarithms appear constantly in algorithm analysis because they describe how quickly we can halve a problem size. When a problem gets smaller by a factor of 2 each step, we only need `log₂(n)` steps to reduce it to size 1.

---

## 2. Powers of 2 — Memorize This Table

Knowing powers of 2 by heart is essential for algorithm work and for understanding computing infrastructure.

| Exponent | Power of 2 | Approximate Value | Real-World Context |
|----------|-------------|-------------------|-------------------|
| 2⁰       | 1           | 1                 | Base case         |
| 2¹       | 2           | 2                 | Binary digit      |
| 2²       | 4           | 4                 | Nibbles           |
| 2³       | 8           | 8                 | Bytes             |
| 2⁴       | 16          | 16                | Hex digit         |
| 2⁵       | 32          | 32                |                   |
| 2⁶       | 64          | 64                | Common cache line |
| 2⁷       | 128         | 128               |                   |
| 2⁸       | 256         | 256               | IPv4 octets       |
| 2⁹       | 512         | 512               |                   |
| 2¹⁰      | 1,024       | ~1K               | Kibi prefix       |
| 2¹⁶      | 65,536      | ~64K              | 16-bit address space |
| 2²⁰      | 1,048,576   | ~1M               | Mebi prefix, 1 MiB |
| 2³⁰      | 1,073,741,824 | ~1B               | Gibi prefix       |
| 2³²      | 4,294,967,296 | ~4B               | IPv4 address space |
| 2⁴⁰      | 1,099,511,627,776 | ~1T               | Tebi prefix       |

### Quick Estimation Rules

- **2¹⁰ ≈ 10³** (1024 ≈ 1000) — useful for converting between powers of 2 and powers of 10
- **2²⁰ ≈ 10⁶** (1 MiB ≈ 1 million bytes)
- **2³⁰ ≈ 10⁹** (1 GiB ≈ 1 billion bytes)

### DevOps Connections

#### IPv4 Addresses
An IPv4 address is a 32-bit number, giving exactly 2³² = 4,294,967,296 possible addresses. This is why IPv4 exhaustion became a crisis. Each octet in `192.168.1.1` represents 8 bits, so `192.168.1` is really `11000000.10101000.00000001` in binary.

#### Subnet Masks
Subnet masks like `255.255.255.0` (CIDR /24) divide the address space. A /24 network has 2⁸ = 256 addresses (254 usable hosts). A /16 has 2¹⁶ addresses. Kubernetes pod CIDRs often use /16 or /24 to separate node networks.

#### Kubernetes Node CIDRs
When Kubernetes assigns a CIDR to each node, the size of the CIDR determines how many pods can run on that node. If each node gets a /24 (2⁸ = 256 addresses), you know immediately that any single node cannot run more than ~250 pods without adjusting the CIDR size.

---

## 3. Why Log n Appears in Algorithm Analysis

Many important algorithms work by **halving the problem size at each step**. This halving is where the logarithm originates.

### Binary Search: The Canonical Example

Binary search finds a target in a sorted array by repeatedly halving the search space:

```
sorted array: [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
               0  1  2  3  4   5   6   7   8   9
               ^                               ^
             left                           right

Step 1: mid = (0 + 9) / 2 = 4 → arr[4] = 9
        Is 9 == target? No. Is 9 > target? Yes.
        → Search left half: [1, 3, 5, 7]
```

Each comparison eliminates half the remaining elements. With n elements:
- After 1 step: at most n/2 elements remain
- After 2 steps: at most n/4 elements remain
- After k steps: at most n/2ᵏ elements remain

We stop when n/2ᵏ ≤ 1, meaning k ≤ log₂(n).

### Recurrence Relation Analysis

The time complexity of binary search follows this recurrence:

```
T(n) = T(n/2) + O(1)
```

This means "to solve a problem of size n, solve a problem of size n/2 and do O(1) additional work."

Using the Master Theorem (case 2): `T(n) = O(log n)`

The recurrence tree looks like:
```
            T(n)
              │
         T(n/2) + O(1)
            │
       T(n/4) + O(1)
          │
       T(n/8) + O(1)
         ...
         |
    T(1) + (log n - 1) × O(1)
```

The height of this tree is log n, and at each level we do O(1) work, giving O(log n) total.

---

## 4. Logarithm Properties

These algebraic rules are essential for manipulating logarithmic expressions in algorithm analysis and proofs.

### Product Rule
```
log_b(x · y) = log_b(x) + log_b(y)
```

Proof: Let log_b(x) = m and log_b(y) = n, so bᵐ = x and bⁿ = y.
Then x · y = bᵐ · bⁿ = bᵐ⁺ⁿ.
Therefore log_b(x · y) = m + n = log_b(x) + log_b(y).

Example: log₂(8 · 4) = log₂(32) = 5, and log₂(8) + log₂(4) = 3 + 2 = 5.

### Quotient Rule
```
log_b(x / y) = log_b(x) - log_b(y)
```

Proof: Similar to product rule, using bᵐ / bⁿ = bᵐ⁻ⁿ.

Example: log₂(8 / 2) = log₂(4) = 2, and log₂(8) - log₂(2) = 3 - 1 = 2.

### Power Rule
```
log_b(xⁿ) = n · log_b(x)
```

Example: log₂(8³) = log₂(512) = 9, and 3 · log₂(8) = 3 · 3 = 9.

### Log of Base Itself
```
log_a(a) = 1
```

Because a¹ = a.

### Change of Base Formula
```
log_b(x) = log_a(x) / log_a(b)
```

This shows that changing the base only multiplies by a constant factor.

### Asymptotic Irrelevance of Base

**The base of a logarithm does not affect the asymptotic order.**

Proof using change of base:
```
log₂(n) = log₁₀(n) / log₁₀(2) = log₁₀(n) × constant
```

Since constants are dropped in Big-O notation, `log₂(n) = O(log₁₀(n)) = O(log n)`.

This is why we write `O(log n)` without specifying the base — any base gives the same asymptotic complexity up to a constant factor.

### Useful Identities

- `log_b(1) = 0` (because b⁰ = 1)
- `log_b(bⁿ) = n`
- `b_log_b(x) = x`
- `log_b(x) = log_c(x) / log_c(b)`

---

## 5. Binary Search: Step-by-Step Walkthrough

Binary search is the most important application of logarithms in DSA. Master it completely.

### Algorithm

```
function binary_search(arr, target):
    left = 0
    right = len(arr) - 1

    while left <= right:
        mid = (left + right) // 2

        if arr[mid] == target:
            return mid          # Found!
        elif arr[mid] < target:
            left = mid + 1      # Target is in right half
        else:
            right = mid - 1     # Target is in left half

    return -1                   # Not found
```

### Worked Example

Search for `7` in the sorted array: `[1, 3, 5, 7, 9, 11, 13]`

**Initial state:**
```
Array index:  0   1   2   3   4   5   6
Array value: [1] [3] [5] [7] [9] [11] [13]
              L                       R
left = 0, right = 6, mid = 3
```

**Step 1:** `arr[3] = 7` equals target. Return index 3.

Result: Found at index 3 after 1 comparison. Total: O(1) = O(log 7) ≈ 3 steps max.

### Search for `9`

**Initial state:**
```
left = 0, right = 6, mid = 3
arr[3] = 7 < 9, so search RIGHT half
left = 4
```

**Step 2:**
```
left = 4, right = 6, mid = (4 + 6) // 2 = 5
arr[5] = 11 > 9, so search LEFT half
right = 4
```

**Step 3:**
```
left = 4, right = 4, mid = (4 + 4) // 2 = 4
arr[4] = 9 equals target. Return index 4.
```

Result: Found at index 4 after 3 comparisons. For n=7, max is ceil(log₂(7)) = 3. We used exactly 3!

### Search for `4` (not present)

**Initial state:**
```
left = 0, right = 6, mid = 3
arr[3] = 7 > 4, search LEFT half
right = 2
```

**Step 2:**
```
left = 0, right = 2, mid = (0 + 2) // 2 = 1
arr[1] = 3 < 4, search RIGHT half
left = 2
```

**Step 3:**
```
left = 2, right = 2, mid = (2 + 2) // 2 = 2
arr[2] = 5 > 4, search LEFT half
right = 1
```

**Step 4:**
```
left = 2, right = 1 → left > right, exit loop
```

Result: Not found. 3 comparisons on a 7-element array.

### Time Complexity Proof

Worst case: we keep halving until the array has 1 element.

Starting with n elements:
- After k halvings: n / 2ᵏ ≤ 1
- Solving for k: 2ᵏ ≥ n
- Therefore: k ≥ log₂(n)

So worst case is O(log n).

---

## 6. Logarithm in Recurrence Relations

Recurrence relations describe recursive algorithms. The logarithm appears whenever an algorithm halves the problem at each step.

### Case 1: T(n) = T(n/2) + O(1)

This is binary search. Using the Master Theorem with a=1, b=2, f(n)=O(1):
- n^(log_b a) = n^(log₂ 1) = n⁰ = 1
- f(n) = O(1) = Θ(n⁰)

Case 2 applies: f(n) = Θ(n^(log_b a) · logᵏ n) with k=0
→ T(n) = Θ(log n)

### Case 2: T(n) = 2T(n/2) + O(n)

This is merge sort. Using the Master Theorem with a=2, b=2, f(n)=O(n):
- n^(log_b a) = n^(log₂ 2) = n¹ = n
- f(n) = O(n) = Θ(n¹)

Case 2 applies: f(n) = Θ(n^(log_b a) · logᵏ n) with k=0
→ T(n) = Θ(n log n)

### Other Common Recurrences

| Recurrence | Algorithm | Solution |
|------------|-----------|----------|
| T(n) = T(n/2) + O(1) | Binary search | O(log n) |
| T(n) = 2T(n/2) + O(n) | Merge sort, heap build | O(n log n) |
| T(n) = T(n/2) + O(n) | QuickSort (worst) | O(n log n) |
| T(n) = 2T(n/2) + O(1) | Binary tree traversal | O(n) |
| T(n) = T(n-1) + O(1) | Sequential search | O(n) |

### Solving Recurrences by Expansion

For T(n) = T(n/2) + 1 with T(1) = 0:

```
T(n) = 1 + T(n/2)
     = 1 + 1 + T(n/4)
     = 1 + 1 + 1 + T(n/8)
     ...
     = k + T(n/2ᵏ)

Set n/2ᵏ = 1 → k = log₂(n)
T(n) = log₂(n) + T(1) = log₂(n)
```

For T(n) = 2T(n/2) + n with T(1) = 0:

```
T(n) = n + 2T(n/2)
     = n + 2[(n/2) + 2T(n/4)]
     = n + n + 4T(n/4)
     = 2n + 4T(n/4)
     = 2n + 4[(n/4) + 2T(n/8)]
     = 2n + n + 8T(n/8)
     = 3n + 8T(n/8)
     ...
     = kn + 2ᵏT(n/2ᵏ)

Set n/2ᵏ = 1 → k = log₂(n) → T(n) = n log₂(n) + n·T(1)
T(n) = Θ(n log n)
```

---

## 7. DevOps Angle: Logarithms in Production Systems

### Kubernetes Pod Scheduling

When the Kubernetes scheduler places a pod, it filters nodes through predicates and priorities. The scheduler doesn't try every possible node in sequence — it uses predicates to rapidly eliminate impossible candidates.

If you have 10,000 nodes and predicates eliminate half with each check, you need only log₂(10,000) ≈ 14 steps to find viable nodes. The scheduler's decision tree is logarithmic in the cluster size.

Understanding this helps you tune predicates and priorities. If a predicate is O(n) on node count, it could become a bottleneck at scale.

### Binary Search on Sorted CloudWatch Metrics

CloudWatch logs can be queried with time filters. If you have logs from the past 30 days and want to find an error that occurred around 3:00 PM yesterday, you don't scan all logs. A binary search on time windows narrows it down in ~5 steps (log₂(30) ≈ 5).

Similarly, when using CloudWatch Insights to find a specific event, the time-partitioned storage means queries effectively binary-search across partitions.

### etcd's B-tree Operations

etcd stores keys in a B-tree (specifically, a buffered B-tree). Operations like finding, inserting, and deleting have O(log n) complexity where n is the number of keys.

For a Kubernetes cluster with 10,000 keys, each lookup requires only ~14 comparisons. This is why etcd can serve thousands of requests per second despite being a consistent key-value store.

The fsync overhead and disk I/O matter more than the tree height at this scale, which is why etcd uses write-ahead logs and periodic snapshots.

### Logarithmic Scaling in Distributed Systems

When designing distributed systems, logarithmic decisions appear in:
- **Consistent hashing**: finding the responsible node in O(log n) via ring traversal
- **Load balancing**: binary search on sorted server health scores
- **Service discovery**: hierarchical registries that reduce lookup to O(log n)

Understanding logarithmic complexity helps you reason about when scaling breaks down and why certain design choices were made.

---

## 8. Exercises

### Exercise 1: Trace Binary Search Manually

Trace through binary search step by step for each query on the array:
```
[1, 3, 5, 7, 9, 11, 13]
```

For each, show: initial left/right, mid value at each step, which half you search, final result.

a) Find `5` — expected: found at index 2
b) Find `1` — expected: found at index 0
c) Find `13` — expected: found at index 6
d) Find `6` — expected: not found
e) Find `10` — expected: not found

**Solution for (a): Find 5**
```
Initial: left=0, right=6, mid=3
Step 1: arr[3]=7 > 5, right=2
Step 2: left=0, right=2, mid=1
Step 3: arr[1]=3 < 5, left=2
Step 4: left=2, right=2, mid=2
Step 5: arr[2]=5 == 5, return 2
Found at index 2.
```

**Solution for (d): Find 6**
```
Initial: left=0, right=6, mid=3
Step 1: arr[3]=7 > 6, right=2
Step 2: left=0, right=2, mid=1
Step 3: arr[1]=3 < 6, left=2
Step 4: left=2, right=2, mid=2
Step 5: arr[2]=5 < 6, left=3
Step 6: left=3 > right=2, return -1
Not found.
```

### Exercise 2: Find Smallest k Where 2ᵏ ≥ 1000

We need the smallest integer k such that 2ᵏ ≥ 1000.

Calculate powers of 2:
- 2⁹ = 512
- 2¹⁰ = 1024 ≥ 1000

Therefore k = 10.

**Verification:**
```
2¹⁰ = 1024 ≥ 1000 ✓
2⁹ = 512 < 1000 ✗
```
Smallest k = 10.

### Exercise 3: Prove log(n!) = O(n log n) Using Stirling's Approximation

**Stirling's Approximation:**
```
n! ≈ √(2πn) · (n/e)ⁿ
```

Taking log of both sides (natural log):
```
log(n!) ≈ log(√(2πn)) + log((n/e)ⁿ)
        = (1/2)log(2πn) + n·log(n/e)
        = (1/2)log(2πn) + n·log(n) - n·log(e)
        = n·log(n) - n·log(e) + O(log n)
        = O(n·log(n))
```

**Direct Upper Bound (without Stirling):**

For n ≥ 1:
```
n! = 1 · 2 · 3 · ... · n
    ≤ n · n · n · ... · n  (n times)
    = nⁿ

Therefore: log(n!) ≤ log(nⁿ) = n·log(n)
So: log(n!) = O(n log n)
```

**Direct Lower Bound (tight bound):**
```
n! = 1 · 2 · ... · n
   ≥ (n/2)^(n/2)  (since at least half the terms are ≥ n/2)

log(n!) ≥ (n/2) · log(n/2)
        = (n/2) · (log(n) - 1)
        = (n/2) · log(n) - n/2
        = Ω(n log n)
```

Combined with the upper bound, we have Θ(n log n).

### Exercise 4: Determine Maximum Array Size for Binary Search with 10 Comparisons

If we have at most 10 comparisons, what is the largest n we can guarantee finding any element (or determining absence)?

Since binary search does at most ⌈log₂(n)⌉ + 1 comparisons:
```
⌈log₂(n)⌉ + 1 ≤ 10
⌈log₂(n)⌉ ≤ 9
log₂(n) ≤ 9
n ≤ 2⁹ = 512
```

We can handle arrays up to size 512 with 10 comparisons. For n=512, worst case is 10 comparisons.

### Exercise 5: Relate Logarithms to Binary Tree Height

A binary tree with height h has at most 2^(h+1) - 1 nodes.

If we have n nodes, what is the minimum height?
```
n ≤ 2^(h+1) - 1
n + 1 ≤ 2^(h+1)
log₂(n+1) ≤ h+1
h ≥ log₂(n+1) - 1
```

For large n, the height is approximately log₂(n). This connects to binary search's logarithmic depth.

---

## Summary

Key takeaways:
- Logarithms answer "to what power must we raise b to get x?"
- 2¹⁰ = 1024 is the most important power of 2 to memorize
- Binary search achieves O(log n) by halving the search space each step
- Any log base differs only by a constant, so we just write O(log n)
- Log appears in recurrences T(n) = T(n/2) + O(1) → O(log n)
- DevOps examples: IPv4 (2³²), subnet masks, Kubernetes CIDRs, etcd B-tree ops