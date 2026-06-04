# Stage 4 — Problem Solving Framework

**Module:** stage4/problem-solving-framework.md  
**Goal:** The 6-step mental framework for solving any DSA problem under interview pressure.

---

## The 6-Step Framework

Every DSA problem in an interview follows the same structure. Use this framework consistently until it becomes reflex.

---

## Step 0: Clarify (5 min — worth 20 min saved)

Before writing anything, ask:

- **What are the constraints?** Input size (n up to 10⁵? 10⁶?), value range, is it sorted?
- **Are there duplicates?** Can the same value appear multiple times? Does that matter?
- **What is the expected output format?** List of indices? The value itself? Modified in place?
- **What is the edge case?** Empty input? Single element? All same values? Already sorted?
- **Is it a class method or standalone function?** (for real implementation questions)
- **Which language should I use?** Python is faster to write, Go is cleaner for logic. Choose what you're most comfortable with.

**Questions to always ask:**
- "Can I modify the input array?" (yes = O(1) space, no = need a copy)
- "Is the input always valid?" (no = handle empty/null cases)
- "What's the expected complexity?" (interviewer might hint: "aim for O(n)")

**The goal:** Don't assume anything. Every ambiguity costs 2 min upfront to save 20 min going wrong.

---

## Step 1: Draw an Example

Don't jump to code. Draw a concrete example and walk through it.

```python
# Problem: Given an array, find two numbers that sum to target.

# Bad: jumping straight to hashmap
# Good: draw the example first
nums = [2, 7, 11, 15], target = 9

# Walk through:
# 2 + 7 = 9 → return [0, 1] ✓
# What if multiple answers? Return first?
# What if no answer? Return empty?
# What about negative numbers?
nums = [-3, 4, 3, 90], target = 0
# -3 + 3 = 0 → return [0, 2]
```

**The example surfaces:**
- Clarifies output format
- Reveals edge cases you didn't think about
- Gives you something to test against at the end

---

## Step 2: Describe Your Approach (before coding)

Say it out loud. State time and space complexity. Choose one approach and commit.

**Template:**
> "One approach is to use [pattern]. That gives me O([time]) time and O([space]) space. The key insight is [why this works]. I'll go with that."

**Decision tree:**

```
Is the input sorted?
  Yes → Binary search or two-pointer

Does it involve pairs/triplets that sum to a target?
  Yes → Hashmap or two-pointer

Does it involve contiguous subarrays?
  Yes → Sliding window (fixed or variable)

Does it involve parenthesized/balanced structures?
  Yes → Stack

Does it involve trees/graphs?
  Yes → BFS (shortest path) or DFS (explore all)

Is it asking for all solutions/combinations?
  Yes → Backtracking

Does it have optimal substructure + overlapping subproblems?
  Yes → Dynamic programming

Does greedy work? (local optimum → global optimum)
  Yes → Greedy
```

**Start with brute force.** It's always valid and gets you partial credit. Then optimize.

```
Brute force: O(n²), O(1) space
  ↓ can we use a hash map? → O(n), O(n)
  ↓ can we sort? → O(n log n), O(1) or O(n)
  ↓ can we use two pointers? → O(n), O(1)
```

If you can't find a better approach, implement brute force and say "I can optimize this later." Shows you're thinking structurally.

---

## Step 3: Write Pseudocode

Before touching code, write the algorithm in comments.

```python
def two_sum(nums, target):
    # 1. Create hash map: value → index
    # 2. For each num in nums:
    #    a. Compute complement = target - num
    #    b. If complement in hash map → return [hash_map[complement], current_index]
    #    c. Else add (num, index) to hash map
    # 3. Return empty list (no solution)
    pass
```

**Why pseudocode first:**
- Corrects your logic before you're deep in syntax
- Shows interviewer your thought process
- Gives you a roadmap so you don't freeze while coding

---

## Step 4: Code

Keep variable names clean. Talk while coding.

**The talking template:**
> "Now I'm creating a hash map to store values we've seen and their indices. For each number, I check if its complement is already in the map. If yes, I return both indices. If no, I add the current number to the map and move to the next."

**Clean code habits:**
- Don't use `i, j, k` without meaning — `left`, `right`, `start`, `end` are clearer
- Don't mutate input unless told — ask first
- Use early returns to reduce nesting
- Keep functions under 30 lines

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    seen = {}  # value → index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

---

## Step 5: Walk Through Your Code

Test against your example from Step 1.

```python
nums = [2, 7, 11, 15], target = 9

# i=0, num=2, complement=7, seen={}, 7 not in seen → seen={2:0}
# i=1, num=7, complement=2, seen={2:0}, 2 in seen → return [0, 1] ✓
```

**Then test edge cases:**
- Empty array → returns []
- Single element → returns []
- No solution → returns []
- Duplicate values → works? (e.g., [3,3], target=6 → return [0,1])

**If you find a bug:** Don't panic. Say "let me trace through this more carefully" and fix it. Bugs aren't disqualifying — recovery is what matters.

---

## Step 6: State Complexity

> "This runs in O(n) time and uses O(n) additional space for the hash map."

Then ask: "Can we do better?" — sometimes O(n) is the answer, sometimes you can reduce space.

---

## Common Failure Modes

### 1. Jumping into code without clarifying
You write 40 lines, realize the interviewer wanted the result in-place, and have to redo everything.

**Fix:** Always clarify before coding. "Can I modify the input?"

### 2. Not writing an example first
You write code that looks right but fails on `[1, 1, 1], target = 2` because you assumed no duplicates.

**Fix:** Always draw the example, even for Easy problems.

### 3. Getting stuck and staying stuck
You stare at the problem for 3 minutes in silence. Interviewer has no signal that you're thinking.

**Fix:** Say what you're thinking. "So I need to find a pair that sums to target. One way is O(n²) brute force. Another is a hash map. Let me go with the hash map approach."

### 4. Wrong data structure choice (know your cost model)
You use a Python list as a queue (O(n) pop from front). The solution works but is too slow.

**Fix:** Know your cost models. `collections.deque` for O(1) queue operations.

### 5. Not testing edge cases
Your solution works on the happy path but crashes on `[]` or `[1]`.

**Fix:** After coding, immediately test: empty, single element, all same, already sorted, negative numbers.

### 6. Inconsistent variable naming
`arr` in one place, `nums` in another, `array` in a third. Confuses you and the interviewer.

**Fix:** Pick a name and stick with it throughout the function.

### 7. Optimizing too early
You skip brute force, go straight to the optimal solution, make a subtle mistake in the optimization, and have nothing to show for it.

**Fix:** Always have a correct brute force first, then optimize.

---

## The Interview Checklist

```
Before you start:
□ Clarify constraints (n range? duplicates? modify input?)
□ Ask about edge cases (empty? single? negative?)
□ Confirm expected output format (index? value? list?)

Before coding:
□ Draw a concrete example and walk through it
□ Describe your approach + time/space complexity
□ Write pseudocode/comments as roadmap

While coding:
□ Keep variable names clean (left/right, not i/j unless obvious)
□ Talk while coding ("Now I'm doing X")
□ Don't copy-paste — write fresh each time

After coding:
□ Test against your example (step through the loop)
□ Test edge cases: [], [1], [1,1], negatives, large input
□ State time + space complexity
□ Ask: "Can this be improved?"

If stuck at 20 min:
□ Say: "Let me try brute force first"
□ Describe brute force approach
□ If interviewer asks "can you optimize?", then optimize
```

---

## Python Cheat Sheet (for Interviews)

```python
# List operations and their costs:
lst.append(x)       # O(1)
lst.pop()           # O(1) — remove from end
lst.pop(0)          # O(n) — remove from front (use deque!)
lst.insert(0, x)    # O(n) — insert at front (use deque!)
lst.sort()          # O(n log n)
lst.reverse()       # O(n)
x in lst            # O(n) — linear search

# Deque for queue operations:
from collections import deque
dq = deque()
dq.append(x)       # O(1) — enqueue right
dq.popleft()        # O(1) — dequeue left
dq.appendleft(x)    # O(1) — enqueue left
dq.pop()            # O(1) — dequeue right

# Hash map operations:
d = {}
d[key] = value     # O(1) average
key in d            # O(1) average
d.get(key, default) # O(1) average

# Set operations:
s = set()
s.add(x)            # O(1)
x in s              # O(1)

# Sorting and searching:
sorted(arr)         # O(n log n)
bisect.bisect_left(arr, x)  # O(log n) — binary search
min(arr), max(arr)   # O(n)

# String operations:
s.strip()           # O(n)
s.split()           # O(n)
int(s)              # O(n) for long strings
```

---

## Go Cheat Sheet (for Interviews)

```go
// Slices — be careful with nil vs empty
var s []int          // nil slice (len=0, cap=0, works fine)
s = []int{}          // empty slice (len=0, cap=0)
s = make([]int, 0)   // empty slice with capacity

// Appending — reassign if grow beyond capacity
s = append(s, 1)     // O(1) amortized

// Map operations
m := make(map[string]int)
m["key"] = 1         // O(1)
v, ok := m["key"]    // O(1), ok=false if missing
delete(m, "key")     // O(1)

// Slice as stack
stack = append(stack, x)  // push O(1) amortized
top := stack[len(stack)-1]
stack = stack[:len(stack)-1]  // pop

// Slice as queue — use index for dequeue (pop(0) is O(n))
queue := []int{}
queue = append(queue, 1)      // enqueue
val := queue[0]
queue = queue[1:]              // dequeue (O(n) — use deque in real code)

// Sorting
sort.Ints(arr)
sort.Strings(strs)
sort.Slice(arr, func(i, j int) bool { return arr[i] < arr[j] })

// Binary search
import "sort"
i := sort.Search(len(arr), func(i int) bool { return arr[i] >= target })
// returns first index where arr[i] >= target

// String builder
import "strings"
var sb strings.Builder
sb.WriteString("hello")
sb.WriteByte(' ')
sb.WriteRune('w')
result := sb.String()
```

---

## The "What Pattern Is This?" Decision Tree

```
Is it asking about:
├── PARENTHESES / BRACKETS?
│   └── Stack — match opening to closing
│
├── SHORTEST PATH (minimum steps)?
│   └── BFS — queue, explore level by level
│
├── ALL POSSIBILITIES / COMBINATIONS?
│   └── Backtracking — explore, choose, unwind
│
├── ORDERED TRAVERSAL (sorted order)?
│   └── BST / Inorder — left, root, right
│
├── MAXIMUM / MINIMUM in a range?
│   └── Heap — track top-k or bottom-k
│
├── LOOKUP BY KEY?
│   └── Hash map — O(1) average
│
├── MEMOIZATION + SUBPROBLEMS?
│   └── Dynamic programming — 1D or 2D table
│
├── TWO POINTERS (sorted array)?
│   └── Two pointer — start at both ends or slow/fast
│
├── CONTIGUOUS SUBARRAY?
│   └── Sliding window — fixed or variable size
│
└── BIT MANIPULATION?
    └── XOR, AND, OR, shift — common in embedded/cloud infra
```