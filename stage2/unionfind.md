# Stage 2 — Union-Find (Disjoint Set Union)

**Module:** stage2/unionfind.md  
**Goal:** Understand Union-Find — path compression, union by rank, and why it's effectively O(1) per operation.  
**Prerequisites:** Stage 1 (Big-O), Stage 2/graphs.md (graph basics).

---

## 1. What Is Union-Find?

Union-Find tracks which elements belong to which set. It supports two operations:

- **Find(x):** Which set does x belong to? (represented by a "representative" element)
- **Union(x, y):** Merge the set containing x with the set containing y

```
Initial: each element is its own set
{1}  {2}  {3}  {4}  {5}

Union(1, 2): merge sets containing 1 and 2
{1, 2}  {3}  {4}  {5}

Union(3, 4): merge sets containing 3 and 4
{1, 2}  {3, 4}  {5}

Union(2, 3): merge sets containing 2 (in {1,2}) and 3 (in {3,4})
{1, 2, 3, 4}  {5}
```

**Why it matters:**
- Cycle detection in undirected graphs (if two vertices are already connected, adding an edge creates a cycle)
- Connected components in a network
- Kubernetes pod network policies (which pods can talk to which)
- AWS availability zone grouping

---

## 2. Naive Approach — Problem

Using a parent array where `parent[i]` = parent of `i`:

```python
def find_naive(parent, x):
    """O(n) — traverse up the tree."""
    while parent[x] != x:
        x = parent[x]
    return x

def union_naive(parent, x, y):
    """O(n) — find takes O(n)."""
    px, py = find_naive(parent, x), find_naive(parent, y)
    if px != py:
        parent[px] = py
```

**Problem:** If we always attach one tree under another, we get a chain → find becomes O(n). After k operations: O(nk).

**Solution:** Two optimizations:
1. **Union by rank** — attach smaller tree under larger tree
2. **Path compression** — flatten the tree on find

---

## 3. Union by Rank

Union by rank attaches the shallower tree under the deeper tree.

```
Before union(1, 4) with union by rank:

Tree A (rank 2):      Tree B (rank 1):
    1                     4
   / \                    |
  2   3                   5

Union: attach B (rank 1) under A (rank 2):
    1
   /|\
  2 3 4
      |
      5
```

After union by rank, the tree height grows logarithmically at most.

---

## 4. Path Compression

On every `find(x)`, we flatten the path — all nodes along the path point directly to the root.

```
Before find(5):          After find(5):
    1                        1
   / \                      /|\
  2   3                    2 3  4 (now points directly to 1)
     |
     4  ← root            5 ← points to 4, which points to 1
     |
     5
```

This makes subsequent finds O(1) for those nodes.

---

## 5. Python Implementation

```python
class UnionFind:
    """
    Union-Find with path compression and union by rank.
    Near O(1) amortized per operation — actually O(α(n)) where α is inverse Ackermann.
    α(10^80) ≈ 4. So effectively O(1).
    """
    def __init__(self, n: int):
        self.parent = list(range(n))  # parent[i] = i means i is its own set
        self.rank = [0] * n           # rank = tree height upper bound
        self.num_sets = n

    def find(self, x: int) -> int:
        """
        Find the representative (root) of the set containing x.
        Path compression: make all nodes on path point directly to root.
        """
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """
        Merge the set containing x with the set containing y.
        Returns True if a merge happened, False if x and y were already in same set.
        """
        px, py = self.find(x), self.find(y)
        if px == py:
            return False  # already in same set — would create cycle

        # Union by rank: attach smaller tree under larger tree
        if self.rank[px] < self.rank[py]:
            px, py = py, px  # ensure px has rank >= py

        self.parent[py] = px  # attach py under px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1  # height increases only if equal ranks

        self.num_sets -= 1
        return True

    def connected(self, x: int, y: int) -> bool:
        """Check if x and y are in the same set."""
        return self.find(x) == self.find(y)

    def num_disjoint_sets(self) -> int:
        """Number of connected components."""
        return self.num_sets
```

### Trace Through an Example

```python
uf = UnionFind(6)  # 0, 1, 2, 3, 4, 5
# Initial: each is its own set: {0} {1} {2} {3} {4} {5}

uf.union(0, 1)  # merge {0} and {1}
uf.union(1, 2)  # merge {0,1} and {2} → {0,1,2}
uf.union(3, 4)  # merge {3} and {4} → {3,4}
uf.union(1, 3)  # merge {0,1,2} and {3,4} → {0,1,2,3,4}

print(uf.connected(0, 4))   # True — they were merged
print(uf.connected(0, 5))   # False — 5 is separate
print(uf.num_disjoint_sets()) # 2: {0,1,2,3,4} and {5}
```

---

## 6. Go Implementation

```go
package main

import "fmt"

type UnionFind struct {
    parent []int
    rank   []int
    sets   int
}

func NewUnionFind(n int) *UnionFind {
    parent := make([]int, n)
    rank := make([]int, n)
    for i := 0; i < n; i++ {
        parent[i] = i // each element is its own set
        rank[i] = 0
    }
    return &UnionFind{parent: parent, rank: rank, sets: n}
}

func (uf *UnionFind) find(x int) int {
    if uf.parent[x] != x {
        uf.parent[x] = uf.find(uf.parent[x]) // path compression
    }
    return uf.parent[x]
}

func (uf *UnionFind) union(x, y int) bool {
    px, py := uf.find(x), uf.find(y)
    if px == py {
        return false // already in same set
    }
    // Union by rank
    if uf.rank[px] < uf.rank[py] {
        px, py = py, px
    }
    uf.parent[py] = px
    if uf.rank[px] == uf.rank[py] {
        uf.rank[px]++
    }
    uf.sets--
    return true
}

func (uf *UnionFind) connected(x, y int) bool {
    return uf.find(x) == uf.find(y)
}

func (uf *UnionFind) numSets() int {
    return uf.sets
}

func main() {
    uf := NewUnionFind(6)

    uf.union(0, 1)
    uf.union(1, 2)
    uf.union(3, 4)
    uf.union(1, 3)

    fmt.Println("0-4 connected:", uf.connected(0, 4)) // true
    fmt.Println("0-5 connected:", uf.connected(0, 5)) // false
    fmt.Println("Num sets:", uf.numSets())           // 2
}
```

---

## 7. Cycle Detection in Undirected Graphs

**Key insight:** Process edges one by one. For each edge (u, v):
- If `find(u) == find(v)` → u and v are already connected → adding this edge creates a cycle
- Else `union(u, v)` → merge their sets

This is O(E × α(V)) ≈ O(E) for the union-find operations.

```python
def has_cycle(graph_edges: list[tuple[int, int]], num_vertices: int) -> bool:
    """
    Detect cycle in undirected graph using Union-Find.
    graph_edges: list of (u, v) edges
    num_vertices: total vertices (0 to num_vertices-1)
    """
    uf = UnionFind(num_vertices)

    for u, v in graph_edges:
        if not uf.union(u, v):
            # union returned False = already connected = cycle
            return True

    return False


# Test
edges_with_cycle = [
    (0, 1), (1, 2), (2, 0),  # cycle: 0-1-2-0
    (3, 4), (4, 5),
]
edges_without_cycle = [
    (0, 1), (1, 2), (2, 3),
    (3, 4), (4, 5),
]

print("Graph with cycle:", has_cycle(edges_with_cycle, 6))      # True
print("Graph without cycle:", has_cycle(edges_without_cycle, 6))  # False
```

---

## 8. Connected Components

```python
def count_connected_components(n: int, edges: list[tuple[int, int]]) -> int:
    """
    Count connected components in an undirected graph.
    After processing all edges, the number of disjoint sets = number of components.
    """
    uf = UnionFind(n)
    for u, v in edges:
        uf.union(u, v)
    return uf.num_disjoint_sets()


# AWS Availability Zone connectivity
# Suppose we have 5 AZs, some are connected:
az_connections = [
    (0, 1),  # us-east-1a <-> us-east-1b
    (1, 2),  # us-east-1b <-> us-east-1c
    (3, 4),  # us-west-2a <-> us-west-2b
]
print(count_connected_components(5, az_connections))  # 2: {0,1,2} and {3,4}
```

---

## 9. DevOps Angle

| Scenario | Union-Find Use |
|----------|---------------|
| **Network partition detection** | Are two servers in the same network partition after a failure? |
| **Kubernetes pod grouping** | Group pods by namespace using network policies |
| **Multi-account AWS** | Which accounts share a transitive trust relationship? |
| **Service mesh connectivity** | Are two services in the same connectivity group? |
| **Distributed consensus** | Which nodes have agreed on a value? |
| **Terraform state** | Which resources are in the same state file/module? |

```python
# Example: Network partition detection
# Simulate 6 servers in 2 AZs. A network partition separates AZ1 from AZ2.
# After partition: AZ1 servers are isolated, AZ2 servers are isolated.
# Union-Find can detect: which servers can still reach each other?

class NetworkPartitionDetector:
    """Detect network partitions using Union-Find."""
    def __init__(self, servers: list[str]):
        self.index = {s: i for i, s in enumerate(servers)}
        self.uf = UnionFind(len(servers))
        self.servers = servers

    def link(self, server1: str, server2: str):
        """Establish network link between two servers."""
        self.uf.union(self.index[server1], self.index[server2])

    def partition(self, server1: str, server2: str):
        """Simulate partition: servers become unreachable."""
        # In real implementation, this would remove links
        # For simulation, we just mark them as partitioned
        pass

    def connected(self, server1: str, server2: str) -> bool:
        return self.uf.connected(self.index[server1], self.index[server2])


net = NetworkPartitionDetector(["s1", "s2", "s3", "s4", "s5", "s6"])

# AZ1: s1, s2, s3 (connected)
net.link("s1", "s2")
net.link("s2", "s3")

# AZ2: s4, s5, s6 (connected)
net.link("s4", "s5")
net.link("s5", "s6")

# Cross-AZ links (before partition)
net.link("s3", "s4")  # was connected

# Partition happened: s3 and s4 can no longer communicate
# net.partition("s3", "s4")

print("s1 ↔ s2:", net.connected("s1", "s2"))  # True (same AZ)
print("s1 ↔ s6:", net.connected("s1", "s6"))  # True (was connected via s3-s4)
# After partition: s1 and s6 would be disconnected
```

---

## 10. Exercises

### Exercise 1: Basic Union-Find Operations

```python
uf = UnionFind(5)  # elements 0, 1, 2, 3, 4
# After: union(0,1), union(1,2), union(3,4)
# Check: connected(0,2) → True
# Check: connected(0,3) → False
# Check: num_disjoint_sets() → 2
```

### Exercise 2: Detect Cycle in Graph

```python
# Given edges: [(0,1), (1,2), (2,0), (3,4)]
# Should detect cycle at edge (2,0)
```

### Exercise 3: Number of Islands (Union-Find version)

```python
def num_islands_union_find(grid: list[list[str]]) -> int:
    """
    Count islands using Union-Find instead of BFS/DFS.
    Each land cell is a node. Union adjacent land cells.
    Island count = number of disjoint land sets.
    """
    pass

grid = [
    ['1', '1', '0'],
    ['1', '1', '0'],
    ['0', '0', '1'],
]
print(num_islands_union_find(grid))  # 2 islands
```

### Exercise 4: Go — Network Connectivity

```go
// Implement a NetworkConnectivity struct using Union-Find
// AddLink(server1, server2)
// AreConnected(server1, server2) bool
// NumberOfNetworks() int

// Test with 6 servers, 3 links forming 2 networks
```
