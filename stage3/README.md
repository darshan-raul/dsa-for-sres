# Stage 3: Algorithmic Patterns

## What Are Algorithmic Patterns?

In Stages 1 and 2 you built solid foundations: arrays, linked lists, trees, hash tables, recursion, and complexity analysis. You can solve individual problems when they map directly to a single data structure. But here's the uncomfortable truth — most LeetCode Easy and Medium problems are not snowflakes. They are compositions of a small set of recurring **algorithmic patterns**.

An algorithmic pattern is a template: a mental model that tells you *how* to approach a class of problems. The specific numbers and inputs change; the structure of the solution does not. Master the patterns and you can crack problems you've never seen before.

## Why 80% Is Just Combinations

Across the LeetCode problem set, these patterns cover the vast majority of Easy/Medium difficulty problems:

| Pattern | Problems It Solves (representative sample) |
|---|---|
| Binary Search | Search in sorted array, rotated array, infinite array, median, peak finding |
| Two Pointers / Sliding Window | Pair sum, 3Sum, palindrome, container water, trapping rain |
| BFS / DFS on Graphs | Word ladder, number of islands, course schedule, clone graph |
| Dynamic Programming | Climbing stairs, coin change, longest subsequence, house robber |
| Divide and Conquer | Merge sort, closest pair, exponential search |
| Recursion + Memoization | Fibonacci, tribonacci, grid DP, parsing |
| Top K / Heap | Kth largest, median stream, top K frequent elements |
| Graph Traversal | Connected components, detection cycles, topological sort |

A problem like "Find the pair of numbers in a sorted array that sums to target" is not hard on its own — it's binary search applied to a two-pointer walk. "3Sum" is just two-pointer used inside a loop. "Container With Most Water" is two-pointer with a greedy insight. "Search in Rotated Sorted Array" is binary search with a modified comparison. Every new problem is often just two known patterns composed together.

Getting good at these patterns means:
- You stop memorizing solutions and start deriving them.
- You can walk into an interview confident you'll find the pattern.
- You stop hitting a wall on Medium problems.

## Stage 3 Modules

### Module 1: Binary Search
- Sorted array prerequisite: binary search only works on sorted input or input that can be interpreted as sorted.
- Core mechanic: O(log n) narrowing — halve the search space each step.
- Implementations in Python (iterative + recursive) and Go.
- Finding boundaries: lower bound and upper bound techniques.
- Classic apps: rotated array search, peak finding, infinite array search, median of sorted arrays.
- DevOps angle: searching sorted logs by timestamp, locating config versions.

### Module 2: Two Pointers
- When to use: sorted input + target sum, palindrome checking, window-based aggregation.
- Classic problems: remove duplicates, valid palindrome, 3Sum, container with most water, trapping rain water.
- Sliding window as an extension: useful in DevOps for aggregating metrics over rolling time windows.

## How Stage 3 Connects to Real Interviews

Interview problems are designed to be solved within 30-45 minutes by someone who knows the patterns. The interviewer is not looking for a novel algorithm — they are verifying you can:
1. Identify the pattern quickly (sorted? pair-finding? window?).
2. Implement the core algorithm cleanly without off-by-one errors.
3. Handle edge cases (empty input, single element, duplicates).
4. Reason about time and space complexity.
5. Possibly adapt the pattern to a slightly novel constraint.

The patterns in Stage 3 are the ones that come up most frequently in live coding rounds. Binary search and two-pointer are near-certain to appear in some form. Getting fast and accurate with them directly translates to higher interview pass rates.

## Study Approach: Pattern by Pattern

Do NOT solve random problems. Instead, follow this approach:

### Step 1: Understand the Pattern Purely
Before touching a problem, understand the pattern in isolation. For binary search: know exactly when to use `<` vs `<=`, know how to find lower bound vs exact match, know the loop invariant.

### Step 2: Solve 2-3 Classic Problems Per Pattern
Pick the 2-3 most canonical problems for each pattern. Solve them from scratch, no hints. Time yourself.

### Step 3: Solve Unseen Problems Using the Pattern
Only after you can reliably solve canonical problems should you attempt new ones. The pattern should feel obvious before you move on.

### Step 4: Compositions
Once individual patterns are solid, practice problems that combine two patterns. These are the Medium-Hard problems.

### Step 5: Mock Interviews
When ready, do timed mock interviews using only Easy/Medium problems. Treat it like a real interview: no notes, no hints.

## Quick Reference

- **Binary search applies when**: input is sorted (or has a sorted property you can exploit), you're looking for a specific value or boundary.
- **Two pointers apply when**: you need to examine pairs of elements in a sorted array, check palindrome properties, compute something that depends on left/right positions, or track a window.
- **Sliding window applies when**: you need to compute something over all contiguous subarrays of length k — common in metrics aggregation.

## Prereqs Before Starting

- Comfortable with arrays, loops, and complexity analysis (Stage 1).
- Comfortable with Python syntax for implementations.
- Optionally comfortable with Go syntax.
- A willingness to stop memorizing and start reasoning.

---

*Next: Begin with `binary-search.md` — the most foundational pattern.*
