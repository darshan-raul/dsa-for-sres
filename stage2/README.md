# Stage 2 — Core Data Structures

**Goal:** Know what each structure IS, what operations cost, and when to reach for it.

Stage 1 gave you the language to talk about cost. Stage 2 gives you the actual containers. Stage 3 gives you the patterns that combine them. This stage is the bridge — the place where abstract complexity claims become concrete, implementable choices.

---

## The One Rule

> **Always know your cost model before reaching for a structure.**

"Don't use a hash map just because it sounds fast" is the data structure equivalent of "don't optimize early." But the inverse is equally true: reaching for an array when you need O(1) lookups is a rookie mistake that will haunt you in production.

Every data structure is a trade-off. Arrays give you O(1) random access but O(n) insertions. Hash maps give you O(1) average lookup but烂 (poor) worst case and no ordering. Know what you're trading before you commit.

---

## Stage 2 Bridge: Stage 1 → Stage 2 → Stage 3

```
Stage 1: "How fast is arr[i]?"          → Answer: O(1) — because random access
Stage 2: "Which structure for which ops?" → Arrays for indexed access, Maps for key lookup
Stage 3: "How do I combine them?"        → Two-pointer on sorted array, sliding window, etc.
```

Stage 1's Big-O is the **grammar**. Stage 2's data structures are the **vocabulary**. Stage 3's patterns are the **sentences**.

---

## The 8 Modules

### 2A — Arrays & Strings
Contiguous memory, O(1) indexed access, O(n) insert/delete. Two-pointer and sliding window patterns live here.

### 2B — Hash Maps
Key-value store with O(1) average insert/lookup/delete. The backbone of counters, caches, lookups.

### 2C — Linked Lists
Node-pointer structure with O(1) insert/delete at ends, O(n) random access. Foundation for stacks and queues.

### 2D — Stacks & Queues
LIFO and FIFO abstractions. Stack for DFS, expression parsing, undo. Queue for BFS, scheduling.

### 2E — Trees
Hierarchical data. BST gives O(log n) search. Tries give O(k) string operations where k = key length.

### 2F — Heaps
Priority queue. O(log n) insert and extract. Essential for top-k problems and merging sorted streams.

### 2G — Graphs
Nodes + edges. Adjacency list for sparse graphs, matrix for dense. BFS/DFS are the fundamental traversals.

### 2H — Union-Find
Disjoint set with path compression and union by rank. O(α(n)) amortized — effectively constant.

---

## Checklist: What to Implement

### Arrays (2A)
- [ ] Implement a static array with O(1) random access
- [ ] Demonstrate that `list.insert(0, x)` is O(n) and `list.append` is O(1) — benchmark it
- [ ] Two-pointer two-sum in sorted array (Python + Go)
- [ ] Sliding window max for k=3 (Python + Go)

### Hash Maps (2B)
- [ ] Implement a hash map with chaining (Python dict style)
- [ ] Word frequency counter using `defaultdict`
- [ ] Anagram checker using character count hash map
- [ ] Simple TTL cache using `dict + timestamp`

### Linked Lists (2C)
- [ ] Singly linked list — insert at head, tail, delete by value
- [ ] Doubly linked list
- [ ] Floyd's cycle detection
- [ ] Reverse a linked list

### Stacks & Queues (2D)
- [ ] Stack using array, Stack using linked list
- [ ] Queue using array (circular), Queue using linked list
- [ ] Evaluate postfix expression (stack)
- [ ] BFS using queue

### Trees (2E)
- [ ] BST — insert, search, inorder traversal
- [ ] Trie — insert, search, prefix search
- [ ] Tree traversal: preorder, postorder, level-order

### Heaps (2F)
- [ ] Min-heap using array (Python + Go)
- [ ] Max-heap using array (Python + Go)
- [ ] Top-k elements from stream
- [ ] Merge k sorted lists

### Graphs (2G)
- [ ] Adjacency list implementation (Python + Go)
- [ ] BFS shortest path
- [ ] DFS connected components
- [ ] Detect cycle in undirected graph

### Union-Find (2H)
- [ ] Implement with path compression and union by rank
- [ ] Number of connected components
- [ ] Cycle detection in undirected graph

---

## DevOps Angle

You've used all of these already:

- `/etc/hosts` is a flat array — line-by-line processing
- Environment variables are a map — `ENV["API_KEY"]`
- CI/CD stage graph is a DAG — topological sort for dependency resolution
- Kubernetes pod scheduling uses heap-based priority queue
- Service mesh routing uses graph shortest path (Dijkstra variants)

We name what you already do. Then we give you the formal model so you can reason about it precisely.