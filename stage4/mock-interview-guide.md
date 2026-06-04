# Stage 4 — Mock Interview Guide

**Module:** stage4/mock-interview-guide.md  
**Goal:** Build the ability to perform under pressure — talking while thinking, managing time, recovering from mistakes.

---

## Why Mock Interviews Matter

You can solve problems alone for hours and still fail in a real interview. The difference is:
- **Talking while thinking** — your brain splits between problem and communication
- **Time pressure** — 30 minutes feels very different when someone is watching
- **Unknown problems** — you don't know the trick before you see it
- **Evaluation pressure** — the stakes change how your brain works

Mock interviews build the specific muscle that solo practice doesn't: **performing under observation**.

---

## Interview Format

Standard DSA interview format:

```
5 min  — Warm up (intro, your background, what to expect)
20 min — Problem solving (approach, code, test)
10 min — Your questions (about team, role, tech stack, culture)

Total: 35–45 min
```

**What the interviewer is evaluating:**
1. **Communication** — Can you explain your thinking? Do you ask good questions?
2. **Analytical ability** — How do you approach an unfamiliar problem?
3. **Code quality** — Is your code clean? Variable names? Edge cases?
4. **Verification** — Do you test your own code? Catch bugs?
5. **Complexity awareness** — Do you discuss time/space tradeoffs?
6. **Recovery** — If stuck, do you recover? Ask good questions?

---

## The Talking Template

Use this consistently. It fills dead air and shows structured thinking.

**When starting:**
> "Let me understand the problem. We have an input of [X], and we need to find [Y]. Can I confirm the constraints — is the input sorted? Are there duplicates? Can I modify the input?"

**When describing approach:**
> "So my thinking is as follows. The key insight is that [X]. One approach is to [Y]. That gives me O([time]) time and O([space]) space. Let me sketch out the algorithm before coding."

**While coding:**
> "Now I'm iterating through the array. For each element, I check [X]. If [Y], I return [Z]. Otherwise, I store the element in the map and move on."

**When stuck:**
> "Let me think through this. I could try [X] but that would be O(n²). A better approach might be [Y]. Can I use a hash map here? Or what about a two-pointer approach on the sorted version?"

**When testing:**
> "Let me trace through this with the example I drew earlier. When i=0, num=2, complement=7... [trace]. That gives the expected output [0, 1] which matches. Let me also test the edge case of an empty array — the loop doesn't run, we return an empty list, which is correct."

---

## Time Management

```
0:00 — Clarify (read problem, ask questions)
0:05 — Draw example, describe approach + complexity
0:10 — Pseudocode (optional, but helps)
0:12 — Start coding
0:25 — If not done, pivot (brute force is fine if optimized isn't working)
0:30 — Test your code against example + edge cases
0:35 — State complexity, discuss improvements
0:40 — Done
```

**The 25-minute wall:** If you're still stuck at 25 minutes with no solution, say:
> "Let me take a step back. The brute force approach would be to check all pairs — that's O(n²). I think the better approach is [pattern], but I'm not quite getting the implementation right. Can I show you the brute force first and then work on optimizing it?"

This shows recovery skills and still gives you partial credit.

---

## When Stuck — The Recovery Playbook

**Level 1: You're silent (1–2 min of not talking)**
Say: "So far I'm thinking this is a two-pointer problem because [reason]. Let me try moving the left and right pointers inward..."

**Level 2: You tried one approach and it's not working (stuck at 10 min)**
Say: "That approach isn't working cleanly. What if I tried it differently? Instead of processing the whole array first, I could process while I go. Or I could use a hash map to track [X] so I don't have to [Y]."

**Level 3: You don't know the pattern (stuck at 15 min)**
Say: "Let me think about this more systematically. If I try brute force, I get [O(n²)]. I could use [data structure] to reduce to O(n) or O(log n). Let me try the hash map approach since we're dealing with [complement pairs / frequency counting]."

**Level 4: You've been coding for 20 min and it's messy**
Say: "My code is getting a bit messy. Let me clean it up by extracting [the duplicate check / the boundary condition] into a helper function. This also makes it clearer to read."

**Level 5: Interviewer gives a hint**
Say: "Oh! That's a great point. [Restate the hint in your own words]. Let me apply that."

---

## After the Mock — The AAR Protocol

After every mock interview, write a brief review:

```
What went well:
- Described approach before coding ✓
- Tested edge cases ✓

What didn't go well:
- Got stuck on the two-pointer boundary condition
- Forgot that Python list.pop(0) is O(n) — should use deque

What to study next:
- Stage 3 / two-pointer.md — practice the boundary logic
- Review deque for queue operations

Could you solve it without hints next time?
- No → this pattern needs 3 more reps
```

**The 3-rep rule:** If you got a problem wrong or needed heavy hints, do 3 more similar problems before moving on. Pattern recognition is built through reps, not through reading.

---

## Practice Platforms

### Pramp (Free — Peer-to-Peer)
- 1-hour sessions with another job seeker
- Both take turns being interviewer and interviewee
- Get real feedback from someone who's also practicing
- **Best for:** Building the talking muscle, getting used to being evaluated

### interviewing.io (Paid — Professional)
- Real engineers from companies (Google, Meta, etc.) as interviewers
- Detailed feedback after each session
- Sometimes leads to actual interview opportunities
- **Best for:** Targeting specific companies, getting professional feedback

### LeetCode Mock Interview
- AI interviewer (automated)
- Timer, whiteboarding interface
- **Best for:** Practice with timer, less pressure than human

### Build Your Own
- Find a friend who knows DSA
- One person solves, the other evaluates
- Rotate roles each session
- **Best for:** No scheduling pressure, practice on your schedule

---

## Weekly Schedule Template

```
Week 1:
- Mon–Wed: NeetCode #1-3 (Easy, two-pointer / hashmap)
- Thu–Fri: Review what gave you trouble
- Weekend: Read Stage 4 / problem-solving-framework.md (it's short)

Week 2:
- Mon–Wed: NeetCode #4-6 (Easy, sliding window / stack)
- Thu–Fri: #7-8 (Medium difficulty, but Easy patterns)
- Weekend: Do first mock interview on Pramp

Week 3:
- Mon–Wed: NeetCode #9-12 (Medium, graph/tree patterns)
- Thu–Fri: #13-15 (Binary search patterns)
- Weekend: Second mock interview

Week 4:
- Mon–Wed: NeetCode #16-20 (DP patterns — this is where most people struggle)
- Thu–Fri: Weakness review (if DP is weak, go back to stage3/dynamic-programming.md)
- Weekend: Third mock interview

Week 5:
- Mon–Wed: NeetCode #21-25 (Medium/Hard mix)
- Thu–Fri: Do the 3 hardest problems from your weak patterns
- Weekend: Review

Week 6:
- Monday–Wednesday: NeetCode remaining problems
- Thursday: Do 5 problems from scratch (no hints, timed)
- Friday: Light review, don't overdo it before the real interview
```

---

## 10 Mistakes to Avoid

### 1. Reading the problem wrong
You code the wrong thing for 15 minutes and have to redo it.

**Fix:** Say the problem back in your own words before starting. "So we're given an array and we need to return indices of two numbers that sum to target. That right?"

### 2. Not asking about edge cases upfront
Your code crashes on an empty array.

**Fix:** Ask: "What happens if the input is empty? If there's no solution?"

### 3. Staying silent when stuck
The interviewer has no signal you're working through it.

**Fix:** Always say what you're thinking, even if it's incomplete. "I'm thinking this might be a two-pointer problem because..."

### 4. Coding the wrong thing because you optimized too early
You skip brute force, go straight to the optimized solution, make a subtle mistake.

**Fix:** Always have a working brute force before you optimize. Then say "I can optimize this later."

### 5. Not testing your code
You present a solution that works on the happy path but crashes on edge cases.

**Fix:** Always test. Walk through your example. Then test: empty, single, duplicates, negatives, large input.

### 6. Wrong variable names that cause bugs
You use `i` in one loop and `i` in an inner loop but they're different scopes, and Python's list comprehension captures the wrong one.

**Fix:** Use descriptive names (`left`, `right`, `start`, `end`) and keep variable scopes tight.

### 7. Not knowing your data structure cost models
You use a Python list as a queue and your solution is O(n²) when it should be O(n).

**Fix:** Review Python cost model before the interview. `pop(0)` is O(n). Use `deque`.

### 8. Panic-selling on a hard problem
You hit a hard problem and freeze. You show no work, give up after 5 minutes.

**Fix:** Always try brute force. Always show your work. Even a wrong optimal approach gets partial credit.

### 9. Forgetting to mention time/space complexity
You code the solution and the interviewer asks "what's the complexity?" and you haven't thought about it.

**Fix:** State complexity when describing your approach, before coding. "This is O(n) time and O(n) space."

### 10. Not practicing with a timer
You can solve problems in 45 minutes at home but freeze at 25 minutes in an interview.

**Fix:** Always practice with a timer. 25 minutes for Easy, 30 minutes for Medium.

---

## Python Cheat Sheet (Quick Reference)

```python
# These are the operations you'll use most in interviews
from collections import deque, defaultdict, Counter
import heapq

# O(1) operations:
list.append(x)       # add to end
list.pop()           # remove from end
deque.append(x)      # add to right
deque.popleft()      # remove from left
dict[key] = value    # insert/update
dict.get(key, None) # lookup
set.add(x)           # add element
x in set             # membership

# O(n) operations (know these so you avoid them when performance matters):
list.pop(0)          # remove from front — use deque instead
list.insert(0, x)    # insert at front — use deque instead
x in list            # linear search — use set instead

# Sorting:
sorted(arr)          # O(n log n), returns new list
arr.sort()           # O(n log n), sorts in place
bisect_left(arr, x)  # O(log n), binary search position

# Heapq (min-heap):
heapq.heappush(heap, x)   # O(log n)
heapq.heappop(heap)       # O(log n)
heapq.heapify(arr)        # O(n)
```

---

## Go Cheat Sheet (Quick Reference)

```go
import (
    "container/heap"
    "container/list"
    "fmt"
    "sort"
)

// Slice operations:
s := make([]int, 0, 10)  // preallocate capacity
s = append(s, 1)         // push O(1) amortized
v := s[len(s)-1]         // top
s = s[:len(s)-1]         // pop O(1)
s = s[1:]                // dequeue O(n) — don't use in hot path

// Map operations:
m := make(map[string]int)
m["key"] = 1
v, ok := m["key"]   // safe access
delete(m, "key")

// Sorting:
sort.Ints([]int{3, 1, 2})  // in place
sort.Slice(arr, func(i, j int) bool { return arr[i] < arr[j] })

// Binary search:
i := sort.Search(len(arr), func(i int) bool { return arr[i] >= target })

// BFS queue:
queue := []int{start}
for len(queue) > 0 {
    node := queue[0]
    queue = queue[1:]
    // process node
}

// DFS (recursive):
func dfs(node *TreeNode) {
    if node == nil { return }
    // process node
    dfs(node.Left)
    dfs(node.Right)
}
```