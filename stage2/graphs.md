# Stage 2 — Graphs

**Module:** stage2/graphs.md  
**Goal:** Implement graph representations, BFS, DFS, and apply them to real problems.  
**Prerequisites:** Stage 1 (Big-O, recursion).

---

## 1. Graph Basics

A graph has **vertices** (nodes) and **edges** (connections between nodes).

```
Graph example:

    A --- B
   /|    |
  / |    |
 C  |    D
   \|   /
    ----
```

| Property | Description |
|----------|-------------|
| **Directed** | Edges have direction (A → B ≠ B → A) |
| **Undirected** | Edges have no direction (A — B = B — A) |
| **Weighted** | Edges have weights (distances, costs, latencies) |
| **Cyclic** | Contains cycles (can loop back to start) |
| **Connected** | Every node is reachable from every other node |

**DevOps real-world graphs:**
- Service mesh: services are vertices, calls between them are directed edges
- Kubernetes networking: pods, services, ingress rules
- AWS multi-account dependencies: account → role → resource
- CI/CD pipeline: stages as nodes, dependencies as edges (DAG!)

---

## 2. Representations

### Adjacency List (Preferred for Most Problems)

```python
# Python: dict of lists
graph: dict[str, list[str]] = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B', 'F'],
    'F': ['C', 'E'],
}
```

```go
// Go: map of slices
graph := map[string][]string{
    "A": {"B", "C"},
    "B": {"A", "D", "E"},
    "C": {"A", "F"},
    "D": {"B"},
    "E": {"B", "F"},
    "F": {"C", "E"},
}
```

### Adjacency Matrix

```python
# 2D list — V × V matrix, 1 if edge exists
# Good for dense graphs, O(1) edge lookup, O(V²) space
vertices = ['A', 'B', 'C', 'D', 'E', 'F']
# Index: A=0, B=1, C=2, D=3, E=4, F=5
adj_matrix = [
    [0, 1, 1, 0, 0, 0],  # A
    [1, 0, 0, 1, 1, 0],  # B
    [1, 0, 0, 0, 0, 1],  # C
    [0, 1, 0, 0, 0, 0],  # D
    [0, 1, 0, 0, 0, 1],  # E
    [0, 0, 1, 0, 1, 0],  # F
]
```

### Comparison

| Representation | Space | Edge Lookup | Traverse |
|---------------|-------|------------|---------|
| Adjacency List | O(V + E) | O(V) worst | O(V + E) |
| Adjacency Matrix | O(V²) | **O(1)** | O(V²) |

**Use adjacency list** for most DSA problems. Use matrix when you need O(1) edge existence checks (dense graphs).

---

## 3. Graph Implementation

```python
from collections import defaultdict
from dataclasses import dataclass
from typing import Optional

@dataclass
class Graph:
    """Undirected graph using adjacency list."""
    adjacency_list: dict[str, list[str]]

    @classmethod
    def from_edges(cls, edges: list[tuple[str, str]]) -> 'Graph':
        adj = defaultdict(list)
        for u, v in edges:
            adj[u].append(v)
            adj[v].append(u)
        return cls(dict(adj))

    def add_vertex(self, v: str) -> None:
        if v not in self.adjacency_list:
            self.adjacency_list[v] = []

    def add_edge(self, u: str, v: str, directed: bool = False) -> None:
        self.adjacency_list.setdefault(u, []).append(v)
        if not directed:
            self.adjacency_list.setdefault(v, []).append(u)

    def bfs(self, start: str) -> list[str]:
        """Breadth-first search — visits level by level."""
        visited = {start}
        queue = [start]
        order = []

        while queue:
            vertex = queue.pop(0)
            order.append(vertex)

            for neighbor in self.adjacency_list.get(vertex, []):
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)

        return order

    def dfs(self, start: str) -> list[str]:
        """Depth-first search — visits deep before wide."""
        visited = set()
        order = []

        def dfs_helper(v: str):
            visited.add(v)
            order.append(v)
            for neighbor in self.adjacency_list.get(v, []):
                if neighbor not in visited:
                    dfs_helper(neighbor)

        dfs_helper(start)
        return order

    def dfs_iterative(self, start: str) -> list[str]:
        """DFS using explicit stack (no recursion)."""
        visited = {start}
        stack = [start]
        order = []

        while stack:
            vertex = stack.pop()
            order.append(vertex)

            for neighbor in self.adjacency_list.get(vertex, []):
                if neighbor not in visited:
                    visited.add(neighbor)
                    stack.append(neighbor)

        return order

    def has_cycle(self) -> bool:
        """
        Detect cycle in undirected graph.
        O(V + E).
        """
        visited = set()

        def dfs_cycle(v: str, parent: str) -> bool:
            visited.add(v)
            for neighbor in self.adjacency_list.get(v, []):
                if neighbor not in visited:
                    if dfs_cycle(neighbor, v):
                        return True
                elif neighbor != parent:
                    # neighbor visited and not parent → cycle
                    return True
            return False

        # Handle disconnected components
        for vertex in self.adjacency_list:
            if vertex not in visited:
                if dfs_cycle(vertex, -1):
                    return True
        return False


# Demo
edges = [
    ('A', 'B'), ('A', 'C'),
    ('B', 'D'), ('B', 'E'),
    ('C', 'F'), ('D', 'D'),  # self-loop
    ('E', 'F'),
]
g = Graph.from_edges(edges)

print("BFS from A:", g.bfs('A'))   # ['A', 'B', 'C', 'D', 'E', 'F']
print("DFS from A:", g.dfs('A'))   # ['A', 'B', 'D', 'E', 'F', 'C']
print("Has cycle:", g.has_cycle()) # True (E ↔ F ↔ C ↔ A... wait C↔A is there)
# Let's check: edges are A-B, A-C, B-D, B-E, C-F, D-self, E-F
# Cycle? A-B-E-F-C-A → Yes
```

---

## 4. BFS — Shortest Path

BFS finds shortest path in **unweighted** graphs.

```python
from collections import deque

def bfs_shortest_path(graph: dict[str, list[str]], start: str, end: str) -> list[str] | None:
    """
    Find shortest path (minimum edges) from start to end.
    O(V + E) time, O(V) space.
    """
    if start == end:
        return [start]

    visited = {start}
    queue = deque([(start, [start])])  # (current_node, path_so_far)

    while queue:
        node, path = queue.popleft()

        for neighbor in graph.get(node, []):
            if neighbor == end:
                return path + [neighbor]

            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))

    return None  # No path


# Example: service mesh
service_mesh = {
    'api-gateway': ['auth-svc', 'order-svc'],
    'auth-svc': ['user-svc', 'api-gateway'],
    'order-svc': ['inventory-svc', 'payment-svc'],
    'inventory-svc': ['order-svc'],
    'payment-svc': ['order-svc', 'notification-svc'],
    'notification-svc': ['payment-svc'],
    'user-svc': ['auth-svc'],
}

print(bfs_shortest_path(service_mesh, 'api-gateway', 'notification-svc'))
# ['api-gateway', 'order-svc', 'payment-svc', 'notification-svc']
```

---

## 5. Number of Islands (Flood Fill)

Classic BFS/DFS problem.

```python
def num_islands(grid: list[list[str]]) -> int:
    """
    Count islands in a 2D grid.
    '1' = land, '0' = water.
    O(rows * cols) time.
    """
    if not grid:
        return 0

    rows, cols = len(grid), len(grid[0])
    islands = 0
    visited = [[False] * cols for _ in range(rows)]

    def bfs(r: int, c: int) -> None:
        """Flood fill the island starting at (r, c)."""
        queue = deque([(r, c)])
        visited[r][c] = True

        while queue:
            row, col = queue.popleft()
            # Check all 4 neighbors
            for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
                nr, nc = row + dr, col + dc
                if 0 <= nr < rows and 0 <= nc < cols:
                    if grid[nr][nc] == '1' and not visited[nr][nc]:
                        visited[nr][nc] = True
                        queue.append((nr, nc))

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and not visited[r][c]:
                bfs(r, c)
                islands += 1

    return islands


grid = [
    ['1', '1', '0', '0', '0'],
    ['1', '1', '0', '0', '0'],
    ['0', '0', '1', '0', '0'],
    ['0', '0', '0', '1', '1'],
]
print(num_islands(grid))  # 3 islands
```

---

## 6. DFS — Connected Components & Topological Sort

```python
def count_connected_components(graph: dict[str, list[str]]) -> int:
    """Count connected components in undirected graph."""
    visited = set()
    count = 0

    def dfs(v: str):
        visited.add(v)
        for neighbor in graph.get(v, []):
            if neighbor not in visited:
                dfs(neighbor)

    for vertex in graph:
        if vertex not in visited:
            dfs(vertex)
            count += 1

    return count


def topological_sort(graph: dict[str, list[str]]) -> list[str]:
    """
    Topological sort for directed acyclic graph (DAG).
    Returns ordering where all edges go from left to right.
    O(V + E) time.
    
    Use case: CI/CD pipeline stages, dependency resolution.
    """
    visited = set()
    stack = []

    def dfs(v: str):
        visited.add(v)
        for neighbor in graph.get(v, []):
            if neighbor not in visited:
                dfs(neighbor)
        stack.append(v)  # post-order: add after exploring neighbors

    for vertex in graph:
        if vertex not in visited:
            dfs(vertex)

    return stack[::-1]  # reverse to get correct order


# Example: CI/CD pipeline
pipeline = {
    'lint': ['test'],
    'test': ['build'],
    'build': ['deploy-staging'],
    'deploy-staging': ['smoke-test'],
    'smoke-test': ['deploy-prod'],
    'deploy-prod': [],
}

print("Topological order:", topological_sort(pipeline))
# ['lint', 'test', 'build', 'deploy-staging', 'smoke-test', 'deploy-prod']
# Lint runs first, deploy-prod runs last — dependencies respected!
```

---

## 7. Go — Graph Implementation

```go
package main

import "fmt"

type Graph struct {
    adjacency map[string][]string
}

func NewGraph() *Graph {
    return &Graph{adjacency: make(map[string][]string)}
}

func (g *Graph) AddEdge(u, v string, directed bool) {
    g.adjacency[u] = append(g.adjacency[u], v)
    if !directed {
        g.adjacency[v] = append(g.adjacency[v], u)
    }
}

func (g *Graph) BFS(start string) []string {
    visited := make(map[string]bool)
    queue := []string{start}
    order := []string{}
    visited[start] = true

    for len(queue) > 0 {
        v := queue[0]
        queue = queue[1:]
        order = append(order, v)

        for _, neighbor := range g.adjacency[v] {
            if !visited[neighbor] {
                visited[neighbor] = true
                queue = append(queue, neighbor)
            }
        }
    }
    return order
}

func (g *Graph) DFS(start string) []string {
    visited := make(map[string]bool)
    order := []string{}

    var dfsHelper func(string)
    dfsHelper = func(v string) {
        visited[v] = true
        order = append(order, v)
        for _, neighbor := range g.adjacency[v] {
            if !visited[neighbor] {
                dfsHelper(neighbor)
            }
        }
    }
    dfsHelper(start)
    return order
}

func (g *Graph) HasCycle() bool {
    visited := make(map[string]bool)
    recStack := make(map[string]bool)

    var dfsCycle func(v string) bool
    dfsCycle = func(v string) bool {
        visited[v] = true
        recStack[v] = true

        for _, neighbor := range g.adjacency[v] {
            if !visited[neighbor] {
                if dfsCycle(neighbor) {
                    return true
                }
            } else if recStack[neighbor] {
                return true
            }
        }

        recStack[v] = false
        return false
    }

    for v := range g.adjacency {
        if !visited[v] {
            if dfsCycle(v) {
                return true
            }
        }
    }
    return false
}

func main() {
    g := NewGraph()
    edges := [][2]string{
        {"A", "B"}, {"A", "C"},
        {"B", "D"}, {"B", "E"},
        {"C", "F"}, {"E", "F"},
    }
    for _, e := range edges {
        g.AddEdge(e[0], e[1], false)
    }

    fmt.Println("BFS from A:", g.BFS("A"))
    fmt.Println("DFS from A:", g.DFS("A"))
    fmt.Println("Has cycle:", g.HasCycle())
}
```

---

## 8. DevOps Angle

| Scenario | Graph Type | Problem |
|----------|------------|---------|
| **Service mesh** | Directed | Find shortest service dependency path |
| **CI/CD pipeline** | DAG (directed, acyclic) | Topological sort for stage ordering |
| **Kubernetes network policies** | Directed | Find reachable pods |
| **AWS account hierarchy** | Tree | Find root account, traverse OU hierarchy |
| **Network partition** | Undirected | Find disconnected components |
| **Route monitoring** | Weighted directed | Shortest latency path (Dijkstra later in Stage 3) |

```python
# Example: Kubernetes pod-to-pod communication graph
k8s_network = {
    'ingress': ['api-gateway'],
    'api-gateway': ['auth-svc', 'order-svc'],
    'auth-svc': ['user-db'],
    'order-svc': ['inventory-svc', 'payment-svc', 'notification-svc'],
    'inventory-svc': ['inventory-db'],
    'payment-svc': ['payment-db'],
    'notification-svc': ['email-svc'],
    'user-db': [],
    'inventory-db': [],
    'payment-db': [],
    'email-svc': [],
}

# Find all services that depend on auth-svc (reverse BFS from auth-svc)
def find_dependents(graph, target):
    """Find all nodes that depend on target (reverse edges)."""
    dependents = []
    # Build reverse graph
    reverse = defaultdict(list)
    for node, neighbors in graph.items():
        for n in neighbors:
            reverse[n].append(node)

    # BFS from target in reverse graph
    visited = {target}
    queue = [target]
    while queue:
        node = queue.pop()
        for dep in reverse[node]:
            if dep not in visited:
                visited.add(dep)
                dependents.append(dep)
                queue.append(dep)
    return dependents

print(find_dependents(k8s_network, 'auth-svc'))
# All services that would be affected if auth-svc goes down
```

---

## 9. Exercises

### Exercise 1: BFS Shortest Path

```python
# Given the service mesh graph above,
# Find shortest path from 'ingress' to 'payment-db'
# Answer: ['ingress', 'api-gateway', 'order-svc', 'payment-svc', 'payment-db']
```

### Exercise 2: Number of Islands

```python
grid = [
    ['1', '1', '1', '1', '0'],
    ['1', '1', '0', '1', '0'],
    ['1', '1', '0', '0', '0'],
    ['0', '0', '0', '0', '0'],
]
# Answer: 1 (one island)
```

### Exercise 3: Detect Cycle in Undirected Graph

```python
# Graph with cycle: A-B-C-A
# Graph without cycle: A-B-C (tree)
```

### Exercise 4: Topological Sort — Docker Build Order

```python
dockerfile_deps = {
    'base': [],
    'deps': ['base'],
    'app': ['deps'],
    'test': ['app'],
    'deploy': ['test'],
}
# Find correct build order respecting dependencies
```

### Exercise 5: Go — Word Ladder

```go
// Implement BFS shortest path transformation:
// Begin: "hit"
// End:   "cog"
// Dictionary: ["hot","dot","dog","lot","log","hit","cog"]
// Shortest path: hit -> hot -> dot -> dog -> cog (5 words)
```
