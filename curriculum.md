---
title: DSA Prep Curriculum
description: Zero to comfortable — a structured curriculum for DevOps/cloud engineers to master DSA fundamentals
author: dashy
created: 2026-06-04
tags: [dsa, curriculum, devops, python, golang]
---

# DSA Prep Curriculum

**Goal:** Go from "brain stopped working" in a DSA interview → solving LeetCode Easy/Medium problems confidently.  
**Audience:** DevOps/cloud architect who codes scripts in Bash, Python, Go. Understands basics and OOP but never formally studied DSA.  
**Philosophy:** DSA is a problem-solving tool, not an academic gatekeep. Learn by building, not by watching.

---

## The Stack

| Language | Role |
|----------|------|
| Python | Primary — fast to write, great for learning concepts |
| Go | Secondary — reinforces understanding through a different mental model |

**You already know both. We use them as levers, not obstacles.**

---

## Curriculum Overview

```
Stage 0 ........ Python & Go Foundations
Stage 1 ........ Mathematical Foundations
Stage 2 ........ Core Data Structures
Stage 3 ........ Algorithmic Patterns
Stage 4 ........ Problem Solving Under Pressure
Stage 5 ........ Advanced Topics
```

---

## Stage 0 — Python & Go Foundations

> If you can write a script in Python or Go, you can do DSA. This stage bridges "scripting" to "structured problem solving."

### 0A — Python 101

**Goal:** Structured, comprehensive Python — not just scripts.

| Module | Topics |
|--------|--------|
| Python 101.1 | Variables, types, strings, f-strings, formatting |
| Python 101.2 | Control flow — if/elif/else, for, while, match |
| Python 101.3 | Functions — args, kwargs, return, closures, decorators |
| Python 101.4 | Data structures — list, dict, set, tuple, collections |
| Python 101.5 | OOP — classes, inheritance, dunder methods, dataclasses |
| Python 101.6 | File I/O, context managers, exceptions |
| Python 101.7 | Iterators, generators, list comprehensions, generator expressions |
| Python 101.8 | Type hints, testing with pytest, virtual environments |

**Why:** DevOps scripts are often linear. DSA requires thinking in structures and algorithms — Python 101 bridges that gap.

### 0B — Go 101

**Goal:** Understand Go's model — stacks well with your existing cloud/infrastructure work.

| Module | Topics |
|--------|--------|
| Go 101.1 | Variables, types, zero values, constants |
| Go 101.2 | Control flow — if/else, for, switch |
| Go 101.3 | Functions — multiple returns, error handling, defer |
| Go 101.4 | Data structures — arrays, slices, maps, structs |
| Go 101.5 | Pointers, interfaces, nil |
| Go 101.6 | Goroutines, channels, select |
| Go 101.7 | Packages, testing with testing.T |
| Go 101.8 | Slices internals (append, copy, slice expressions) |

**Why:** Go's explicit error handling and value semantics force you to think about memory — useful for understanding DSA cost models.

**Status:** ⬜ Not started

---

## Stage 1 — Mathematical Foundations

**Goal:** Build the mental vocabulary for analyzing algorithms.

| Topic | What to Learn | Exit Criterion |
|-------|--------------|----------------|
| Big-O Notation | Time complexity, space complexity, common complexities (O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ)) | Look at any Python/Go snippet and state its complexity |
| Logarithm Basics | Powers of 2, log base 2, the relationship between exponentiation and logarithms | Understand why binary search is O(log n) |
| Recursion Fundamentals | Call stack, base case, recursive tree, stack overflow risk | Draw a recursion tree for fib(n) |
| Modulo Arithmetic | a % b, applications in hashing, circular buffers, indexing | Can use modulo in a hash map context |

**Resources:**
- [Big-O video (any CS50 derivative)](https://www.youtube.com/watch?v=8syQq9B1Xfs)
- Interactive: [Big-O Cheat Sheet](https://www.bigocheatsheet.com/)

**Status:** ⬜ Not started

---

## Stage 2 — Core Data Structures

**Goal:** Know what each structure IS, what operations cost, and when to reach for it.

Implement each from scratch in Python, then in Go.

```
Arrays         O(1) random access, O(n) insert/delete
Strings        Immutable arrays — same cost model
Hash Maps      O(1) average insert/lookup/delete
Linked Lists   O(1) insert/delete at ends, O(n) random access
Stacks         LIFO — DFS, expression parsing, undo
Queues         FIFO — BFS, scheduling
Sets           Unique elements, O(1) membership
Trees          Hierarchical, O(log n) search (balanced)
Heaps          Priority queue, O(log n) insert/extract
Graphs         Nodes + edges — adjacency list vs matrix
```

### 2A — Arrays & Strings

- Static vs dynamic arrays
- Two-pointer technique
- Sliding window
- String immutability and its implications

### 2B — Hash Maps

- Hash function properties
- Collision resolution (chaining vs open addressing)
- Load factor and rehashing

### 2C — Linked Lists

- Singly linked list
- Doubly linked list
- Detect cycles (Floyd's algorithm)
- Reverse a linked list

### 2D — Stacks & Queues

- Implement using arrays and linked lists
- Stack: expression evaluation, DFS
- Queue: BFS, breadth-first traversal
- Deque for O(1) insert/delete at both ends

### 2E — Trees

- Binary search tree (BST)
- Tree traversal: inorder, preorder, postorder, level-order
- Balanced vs unbalanced trees
- Tries (prefix trees)

### 2F — Heaps

- Min-heap vs max-heap
- Priority queue implementation
- Top-k problems
- Merging sorted streams

### 2G — Graphs

- Adjacency list vs adjacency matrix
- Directed vs undirected
- Weighted vs unweighted
- BFS, DFS, cycle detection

### 2H — Disjoint Set / Union-Find

- Find with path compression
- Union by rank
- Applications: connected components, cycle detection

**DevOps angle:** You've already used all of these. `/etc/hosts` is an array. Environment variables are a map. A CI pipeline stage graph is a DAG. We name what you already do.

**Status:** ⬜ Not started

---

## Stage 3 — Algorithmic Patterns

**This is the heaviest stage. 80% of interview problems are variations of these patterns.**

### 3A — Sorting & Searching

| Pattern | Learn It Via |
|---------|-------------|
| Binary search (iterative + recursive) | Find in sorted array, search insert position |
| Two pointers | Pair with target sum in sorted array |
| Sliding window | Max sum subarray of size k, longest substring with k distinct chars |

### 3B — Recursion & Backtracking

| Pattern | Learn It Via |
|---------|-------------|
| Generate permutations | Backtrack on swap |
| Generate subsets | Decision tree |
| N-Queens | Place queens safely |
| Combination sum | Pick or skip |

### 3C — Graph Algorithms

| Pattern | Learn It Via |
|---------|-------------|
| BFS | Shortest path in unweighted graph, word ladder |
| DFS | Connected components, number of islands |
| Topological sort | Course schedule, dependency resolution |
| Union-Find | Graph cycle detection, network connectivity |
| Dijkstra | Shortest path in weighted graph (DevOps: network routing!) |

### 3D — Dynamic Programming

**Start here when scared:** The DP mindset — store subproblem results and reuse them — is something you already do in shell scripting (temp files, intermediate variables).

| Pattern | Learn It Via |
|---------|-------------|
| Fibonacci | Naive recursion → memoization → tabulation |
| 1D DP | Climbing stairs, house robber |
| 2D DP | Grid paths, unique paths with obstacles |
| Partition problems | Subset sum, equal subset partition |
| Longest common subsequence | String similarity (relevance to DevOps: diff, patching) |

### 3E — Greedy Algorithms

| Pattern | Learn It Via |
|---------|-------------|
| Activity selection | Meeting rooms |
| Fractional knapsack | Resource allocation |
| Huffman encoding | Compression |

### 3F — Bit Manipulation

| Pattern | Learn It Via |
|---------|-------------|
| AND, OR, XOR, NOT | Parity check, single number (once interesting) |
| Left/right shift | Multiply/divide by 2 |
| Bit masking | Subsets generation |

### 3G — Tries & String Algorithms

| Pattern | Learn It Via |
|---------|-------------|
| Implement a Trie | Insert, search, prefix search |
| Longest common prefix | Horizontal bar of strings |
| Auto-complete | Prefix matching |

**Practice platform:** [NeetCode 75](https://neetcode.io/problem (blind 75 on their site)) (free, curated) → Blind 75 → LeetCode top 100 liked questions.

**Status:** ⬜ Not started

---

## Stage 4 — Problem Solving Under Pressure

**Goal:** Perform under timed, interview-like conditions.

| Activity | How | Frequency |
|----------|-----|-----------|
| Timed problems | 25-min timer, no hints, LeetCode hard/medium | 3–5x per week |
| Mock interviews | Pramp (free) or self-mock: record yourself | 2x per week |
| Think-aloud practice | Solve out loud, explain every decision | Every session |
| Pattern recognition drills | Given a problem description, identify the pattern before solving | Daily |

**The format interviewers want:**
1. Ask clarifying questions
2. State approach + complexity
3. Code with narration
4. Walk through an example
5. Identify edge cases

**Status:** ⬜ Not started

---

## Stage 5 — Advanced Topics

**For most DevOps roles, Stages 1–4 cover it. Only go here if targeting FAANG or specific companies.**

| Topic | When to Learn |
|-------|--------------|
| Dijkstra with heap | Network routing, service mesh shortest path |
| Bellman-Ford | Negative weight edges (rare but exists in cost optimization) |
| Floyd-Warshall | All-pairs shortest path |
| Segment trees | Range queries (relevant: log monitoring, metrics aggregation) |
| AVL / Red-Black trees | Self-balancing BSTs (internal implementations) |
| Rabin-Karp | String search with hashing |
| A* | Pathfinding |

**DevOps relevance note:** You may never write these in production, but understanding them helps you reason about tools that use them (Kubernetes scheduler = Dijkstra variants, etcd = Raft consensus which uses similar reasoning).

**Status:** ⬜ Not started

---

## Weekly Breakdown

```
Week  1-2: Stage 0  (Python 101 + Go 101 review) — 45 min/day
Week  3-4: Stage 1  (Big-O, recursion basics)    — 45 min/day
Week  5-8: Stage 2  (all data structures)        — 60 min/day
Week  9-16: Stage 3 (patterns, heavy lifting)   — 75 min/day
Week 17-20: Stage 4 (timed mocks)               — 60 min/day
Week 21+:  Stage 5 (advanced, if needed)        — 60 min/day
```

**The one rule:** 1 problem a day > 1 weekend of 50 problems. Consistency over intensity.

---

## Checklist

### Foundation
- [ ] Python 101 — all modules complete
- [ ] Go 101 — all modules complete
- [ ] Big-O notation — can analyze any snippet cold
- [ ] Recursion fundamentals — can draw recursion trees

### Data Structures
- [ ] Array — implement from scratch, understand O(1) access, O(n) insert/delete
- [ ] Hash Map — implement from scratch, understand collision handling
- [ ] Linked List — implement singly + doubly, detect cycles
- [ ] Stack — implement, know DFS use case
- [ ] Queue — implement, know BFS use case
- [ ] BST — implement insert, search, traversal
- [ ] Trie — implement insert, search, prefix search
- [ ] Heap — implement min-heap, know top-k use case
- [ ] Graph — implement adjacency list + BFS + DFS
- [ ] Union-Find — implement with path compression + union by rank

### Patterns
- [ ] Binary search — iterative + recursive, can answer complexity cold
- [ ] Two pointers — sorted array pair sum, palindrome check
- [ ] Sliding window — max subarray size k, longest substring k distinct
- [ ] Backtracking — permutations, subsets, N-Queens
- [ ] BFS — shortest path in unweighted graph
- [ ] DFS — connected components, number of islands
- [ ] Topological sort — course schedule, dependency resolution
- [ ] Union-Find cycle detection — graph cycle in undirected graph
- [ ] Dynamic Programming — fib, house robber, grid paths, subset sum
- [ ] Greedy — activity selection, fractional knapsack
- [ ] Bit manipulation — single number, subsets via bitmask

### Problem Solving
- [ ] Solve 5 Easy LeetCode problems without hints
- [ ] Solve 5 Medium LeetCode problems without hints
- [ ] Complete 3 mock interviews (timed, think-aloud)
- [ ] Given a new problem, identify pattern before solving

### Advanced (optional, only if targeting FAANG)
- [ ] Dijkstra's algorithm
- [ ] Segment trees
- [ ] A* pathfinding
- [ ] Rabin-Karp string search

---

## Resources

| Resource | Type | URL |
|----------|------|-----|
| NeetCode 75 | Problem set | https://neetcode.io/ |
| Blind 75 | Problem set | https://www.teamblind.com/post/Blind-75-LeetCode-Questions |
| Big-O Cheat Sheet | Reference | https://www.bigocheatsheet.com/ |
| Python visualizer | Tool | https://pythontutor.com/ |
| Go data structures visualizer | Tool | https://go.dev/tour/ |
| Pramp | Mock interviews | https://www.pramp.com/ |
| Grind 75 | Problem set | https://www.techinterview.guide/grind-75 |

---

## Project Structure

```
dsaprep/
├── curriculum.md              ← this file
├── python101/
│   ├── README.md
│   ├── python101.1-variables-types.md
│   ├── python101.2-control-flow.md
│   ├── python101.3-functions.md
│   ├── python101.4-data-structures.md
│   ├── python101.5-oop.md
│   ├── python101.6-files-io.md
│   ├── python101.7-iterators-generators.md
│   └── python101.8-testing-environments.md
├── golang101/
│   ├── README.md
│   ├── golang101.1-variables-types.md
│   ├── golang101.2-control-flow.md
│   ├── golang101.3-functions-error-handling.md
│   ├── golang101.4-data-structures.md
│   ├── golang101.5-pointers-interfaces.md
│   ├── golang101.6-goroutines-channels.md
│   ├── golang101.7-packages-testing.md
│   └── golang101.8-slices-internals.md
├── stage1/
│   └── README.md
├── stage2/
│   ├── README.md
│   ├── arrays.md
│   ├── hashmap.md
│   ├── linkedlist.md
│   ├── stack-queue.md
│   ├── trees.md
│   ├── heaps.md
│   ├── graphs.md
│   └── unionfind.md
├── stage3/
│   ├── README.md
│   ├── binary-search.md
│   ├── two-pointers.md
│   ├── sliding-window.md
│   ├── backtracking.md
│   ├── bfs-dfs.md
│   ├── topological-sort.md
│   ├── dynamic-programming.md
│   ├── greedy.md
│   ├── bit-manipulation.md
│   └── tries.md
├── stage4/
│   └── README.md
└── stage5/
    └── README.md
```
