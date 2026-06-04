# Graphs: BFS and DFS Traversal

Graph problems are fundamental in coding interviews and real-world systems. This module covers graph traversal in depth, with state management patterns, followed by classic problems that appear repeatedly in technical interviews.

## 1. Graph Traversal Deep Dive — BFS and DFS with State Management

### Graph Representation

Before we can traverse, we need a graph representation:

```python
from collections import deque

# Adjacency list representation (most common)
class Graph:
    def __init__(self):
        self.graph = {}  # node -> [neighbors]

    def add_edge(self, u, v, directed=False):
        if u not in self.graph:
            self.graph[u] = []
        if v not in self.graph:
            self.graph[v] = []
        self.graph[u].append(v)
        if not directed:
            self.graph[v].append(u)

    def bfs(self, start):
        visited = set()
        queue = deque([start])
        result = []

        while queue:
            node = queue.popleft()
            if node in visited:
                continue
            visited.add(node)
            result.append(node)

            for neighbor in self.graph.get(node, []):
                if neighbor not in visited:
                    queue.append(neighbor)

        return result

    def dfs_recursive(self, start, visited=None):
        if visited is None:
            visited = set()
        visited.add(start)
        result = [start]

        for neighbor in self.graph.get(start, []):
            if neighbor not in visited:
                self.dfs_recursive(neighbor, visited)

        return result

    def dfs_iterative(self, start):
        visited = set()
        stack = [start]
        result = []

        while stack:
            node = stack.pop()
            if node in visited:
                continue
            visited.add(node)
            result.append(node)

            # Add neighbors in reverse order to maintain order
            for neighbor in reversed(self.graph.get(node, [])):
                if neighbor not in visited:
                    stack.append(neighbor)

        return result
```

### BFS — Level by Level Exploration

**When to use BFS:**
- Shortest path in unweighted graph
- Finding connected components
- Level-order traversal
- Graph property propagation (like "does this graph have a cycle?" — no, that's DFS)

**BFS template with level tracking:**

```python
def bfs_with_levels(graph, start):
    visited = {start}
    queue = deque([(start, 0)])  # (node, level)
    levels = []

    while queue:
        node, level = queue.popleft()

        # Process node at current level
        if level >= len(levels):
            levels.append([])
        levels[level].append(node)

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, level + 1))

    return levels
```

**BFS for shortest path:**

```python
def shortest_path(graph, start, end):
    if start == end:
        return [start]

    visited = {start}
    queue = deque([(start, [start])])

    while queue:
        node, path = queue.popleft()

        for neighbor in graph.get(node, []):
            if neighbor == end:
                return path + [neighbor]

            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))

    return None  # No path exists
```

### DFS — Deep Exploration First

**When to use DFS:**
- Detecting cycles
- Topological sorting
- Finding connected components
- Path finding (especially when deep paths matter)
- Generating permutations/subsets

**DFS with state management patterns:**

```python
def dfs_state_management(graph, start):
    """
    DFS with full state tracking.
    Returns discovery time, finish time for each node.
    Useful for cycle detection and topological sort.
    """
    visited = set()
    in_progress = set()  # Nodes currently on the recursion stack
    discovery_time = {}
    finish_time = {}
    time = [0]
    result = []

    def dfs(node):
        visited.add(node)
        in_progress.add(node)
        discovery_time[node] = time[0]
        time[0] += 1

        result.append(node)

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                dfs(neighbor)
            elif neighbor in in_progress:
                # Back edge found — cycle detected!
                pass

        in_progress.remove(node)
        finish_time[node] = time[0]
        time[0] += 1

    dfs(start)
    return result, discovery_time, finish_time
```

**Cycle detection with DFS:**

```python
def has_cycle(graph):
    """
    Detect if directed graph has a cycle.
    Uses three-state marking:
      0 = unvisited
      1 = in current DFS path (gray)
      2 = fully processed (black)
    """
    state = {}  # 0=unvisited, 1=gray, 2=black

    def dfs(node):
        state[node] = 1  # Gray: in progress

        for neighbor in graph.get(node, []):
            if neighbor not in state:
                if dfs(neighbor):
                    return True
            elif state[neighbor] == 1:
                # Back edge to gray node = cycle
                return True

        state[node] = 2  # Black: done
        return False

    for node in graph:
        if node not in state:
            if dfs(node):
                return True

    return False
```

### BFS vs DFS — When to Choose

| Scenario | Choose | Reason |
|---|---|---|
| Shortest path (unweighted) | BFS | Level by level, first time we see target is shortest |
| Cycle detection in directed graph | DFS | Natural for back-edge detection |
| Topological sort | DFS | Post-order finishing times give correct order |
| Finding connected components | Either | Both work, DFS often simpler |
| Deep path exploration | DFS | Uses stack instead of queue, less memory for deep graphs |
| All paths between two nodes | DFS | Easy to modify for storing paths |
| Level-order traversal | BFS | Natural with queue |

### Graph Traversal with Multiple Sources

```python
def multi_source_bfs(graph, sources):
    """
    BFS starting from multiple source nodes simultaneously.
    Returns distances from nearest source.
    """
    visited = set(sources)
    queue = deque(sources)
    distances = {node: 0 for node in sources}

    while queue:
        node = queue.popleft()

        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited.add(neighbor)
                distances[neighbor] = distances[node] + 1
                queue.append(neighbor)

    return distances
```

---

## 2. Clone Graph — Copy with Random Pointer

**Problem:** Given a graph with nodes having neighbors and an additional random pointer, return a deep copy of the graph.

**Challenge:** The random pointer can point to any node, and we need to create a copy before we know all the node references.

**Approach 1: Using a hash map (BFS)**

```python
class Node:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors else []


def clone_graph(node):
    """
    Clone a graph using BFS with a hash map.
    Map: original node -> cloned node
    """
    if not node:
        return None

    # Map from original node to its clone
    clone_map = {node: Node(node.val)}

    queue = deque([node])

    while queue:
        original = queue.popleft()
        cloned = clone_map[original]

        for neighbor in original.neighbors:
            if neighbor not in clone_map:
                clone_map[neighbor] = Node(neighbor.val)
                queue.append(neighbor)

            # Add edge to cloned node's neighbor list
            cloned.neighbors.append(clone_map[neighbor])

    return clone_map[node]
```

**Approach 2: DFS with hash map**

```python
def clone_graph_dfs(node):
    """
    Clone graph using DFS recursion.
    """
    if not node:
        return None

    clone_map = {}

    def dfs(original):
        if original in clone_map:
            return clone_map[original]

        clone = Node(original.val)
        clone_map[original] = clone

        for neighbor in original.neighbors:
            clone.neighbors.append(dfs(neighbor))

        return clone

    return dfs(node)
```

**Approach 3: DFS without extra space (using node manipulation)**

For the random pointer problem specifically, there's a clever 3-step approach:

```python
def clone_with_random_pointer(head):
    """
    Clone a linked list with random pointer, O(1) extra space.
    Steps:
    1. Clone each node and insert right after original
    2. Set up random pointers on cloned nodes
    3. Separate the two lists
    """
    if not head:
        return None

    # Step 1: Clone each node and insert after original
    # A -> A' -> B -> B' -> C -> C'
    current = head
    while current:
        cloned = Node(current.val)
        cloned.next = current.next
        current.next = cloned
        current = cloned.next

    # Step 2: Set up random pointers
    current = head
    while current:
        if current.random:
            current.next.random = current.random.next
        current = current.next.next

    # Step 3: Separate the two lists
    clone_head = head.next
    current = head
    while current:
        cloned = current.next
        current.next = cloned.next
        if cloned.next:
            cloned.next = cloned.next.next
        current = current.next

    return clone_head
```

**For the clone graph problem (generic graph):**

```python
def clone_graph_complete(node):
    """
    Complete clone of graph with neighbors list.
    Uses DFS and handles all edge cases.
    """
    if not node:
        return None

    visited = {}

    def dfs(original):
        if original in visited:
            return visited[original]

        clone = Node(original.val, [])
        visited[original] = clone

        for neighbor in original.neighbors:
            clone.neighbors.append(dfs(neighbor))

        return clone

    return dfs(node)
```

**Complexity:**
- Time: O(V + E) — we visit each node and edge once
- Space: O(V) for the hash map and recursion stack

**Key insight:** The hash map solves the "which node to reference" problem by creating all clones first, then wiring up the edges.

---

## 3. Course Schedule — Detect Cycle in Directed Graph

**Problem:** There are n courses labeled 0 to n-1. Some courses have prerequisites. Given `numCourses` and array `prerequisites` where `prerequisites[i] = [ai, bi]` means you must take course bi before course ai. Determine if it's possible to finish all courses (i.e., detect if there's a cycle).

**Problem analysis:** This is the classic "detecting cycle in a directed graph" problem. If there's a cycle, you can't complete the courses (you'd be stuck in a prerequisite loop).

**Approach 1: DFS with three-color marking**

```python
def can_finish_courses_dfs(numCourses, prerequisites):
    """
    Detect cycle using DFS three-color marking.
    White (0): not visited
    Gray (1): in current path (on recursion stack)
    Black (2): fully processed

    If we encounter a gray node while traversing, there's a cycle.
    """
    # Build adjacency list
    graph = [[] for _ in range(numCourses)]
    for course, prereq in prerequisites:
        graph[course].append(prereq)  # course depends on prereq

    # 0 = white (unvisited), 1 = gray (in progress), 2 = black (done)
    state = [0] * numCourses

    def has_cycle(node):
        state[node] = 1  # Gray: in progress

        for neighbor in graph[node]:
            if state[neighbor] == 1:
                # Back edge to gray = cycle
                return True
            if state[neighbor] == 0:
                if has_cycle(neighbor):
                    return True

        state[node] = 2  # Black: done
        return False

    # Check all nodes (graph may be disconnected)
    for course in range(numCourses):
        if state[course] == 0:
            if has_cycle(course):
                return False

    return True
```

**Approach 2: BFS topological sort (Kahn's algorithm)**

```python
def can_finish_courses_bfs(numCourses, prerequisites):
    """
    Detect cycle using Kahn's algorithm (BFS topological sort).
    If we can't process all nodes, there's a cycle.
    """
    # Build graph and in-degree count
    graph = [[] for _ in range(numCourses)]
    in_degree = [0] * numCourses

    for course, prereq in prerequisites:
        graph[prereq].append(course)  # prereq -> course
        in_degree[course] += 1

    # Start with nodes that have no prerequisites (in-degree = 0)
    queue = deque([i for i in range(numCourses) if in_degree[i] == 0])
    processed = 0

    while queue:
        prereq = queue.popleft()
        processed += 1

        for course in graph[prereq]:
            in_degree[course] -= 1
            if in_degree[course] == 0:
                queue.append(course)

    # If we processed all courses, no cycle; otherwise cycle exists
    return processed == numCourses
```

**Finding the order (Topological Sort):**

```python
def find_order(numCourses, prerequisites):
    """
    Return one valid order to finish all courses.
    If no valid order exists (cycle), return [].
    """
    graph = [[] for _ in range(numCourses)]
    in_degree = [0] * numCourses

    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    queue = deque([i for i in range(numCourses) if in_degree[i] == 0])
    result = []

    while queue:
        prereq = queue.popleft()
        result.append(prereq)

        for course in graph[prereq]:
            in_degree[course] -= 1
            if in_degree[course] == 0:
                queue.append(course)

    return result if len(result) == numCourses else []
```

**Trace:**

```
numCourses = 4, prerequisites = [[1,0], [2,0], [3,1], [3,2]]

Course graph:
0 → 1, 2
1 → 3
2 → 3

Topological sort:
- In-degrees: 0:0, 1:1, 2:1, 3:2
- Queue starts with: [0]
- Pop 0: result=[0], reduce in-degrees: 1→0, 2→0, queue=[1,2]
- Pop 1: result=[0,1], reduce 3→1, queue=[2,3]
- Pop 2: result=[0,1,2], reduce 3→0, queue=[3]
- Pop 3: result=[0,1,2,3]
- Done: [0,1,2,3] is a valid order
```

**Time complexity:** O(V + E) for both approaches
**Space complexity:** O(V + E) for the graph and O(V) for queue/stack

**Key insight:** The DFS approach detects back edges (pointing to a node currently being processed), while BFS topological sort checks if we can process all nodes (if some nodes remain with in-degree > 0, there's a cycle).

---

## 4. Number of Islands Variant — Largest Island

**Problem:** Given a 2D grid of '1's (land) and '0's (water), find the size of the largest island. An island is a group of '1's connected horizontally or vertically.

**Standard number of islands first, then largest:**

```python
def num_islands(grid):
    """
    Count number of islands using BFS/DFS.
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    visited = [[False] * cols for _ in range(rows)]
    count = 0

    def bfs(r, c):
        queue = deque([(r, c)])
        visited[r][c] = True
        size = 0

        while queue:
            row, col = queue.popleft()
            size += 1

            for dr, dc in [(0,1), (0,-1), (1,0), (-1,0)]:
                nr, nc = row + dr, col + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == '1' and not visited[nr][nc]:
                    visited[nr][nc] = True
                    queue.append((nr, nc))

        return size

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and not visited[r][c]:
                count += 1
                bfs(r, c)

    return count
```

**Largest island:**

```python
def largest_island(grid):
    """
    Find the size of the largest island.
    If changing one '0' to '1' is allowed, return that size too.
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    visited = [[False] * cols for _ in range(rows)]

    def bfs(r, c):
        queue = deque([(r, c)])
        visited[r][c] = True
        size = 0

        while queue:
            row, col = queue.popleft()
            size += 1

            for dr, dc in [(0,1), (0,-1), (1,0), (-1,0)]:
                nr, nc = row + dr, col + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == '1' and not visited[nr][nc]:
                    visited[nr][nc] = True
                    queue.append((nr, nc))

        return size

    # Find all existing islands and assign them IDs
    island_id = [[0] * cols for _ in range(rows)]
    island_sizes = {}
    island_count = 0

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and island_id[r][c] == 0:
                island_count += 1
                size = bfs(r, c)
                island_sizes[island_count] = size

                # Mark all cells in this island with its ID
                for rr in range(rows):
                    for cc in range(cols):
                        if island_id[rr][cc] == island_count:
                            pass  # Already set? No, we need to re-traverse...

    # Actually, we need to mark cells during BFS
```

**Correct implementation with marking during BFS:**

```python
def largest_island(grid):
    """
    Find the size of the largest island.
    Option to change one water cell to land.
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    island_id = [[0] * cols for _ in range(rows)]
    island_sizes = {}
    island_count = 0

    def bfs(r, c, island_num):
        queue = deque([(r, c)])
        island_id[r][c] = island_num
        size = 0

        while queue:
            row, col = queue.popleft()
            size += 1

            for dr, dc in [(0,1), (0,-1), (1,0), (-1,0)]:
                nr, nc = row + dr, col + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == '1' and island_id[nr][nc] == 0:
                    island_id[nr][nc] = island_num
                    queue.append((nr, nc))

        return size

    # Find all islands and assign IDs
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1' and island_id[r][c] == 0:
                island_count += 1
                island_sizes[island_count] = bfs(r, c, island_count)

    if island_count == 0:
        return 1  # All water, convert one cell to land

    # Find largest existing island
    max_island = max(island_sizes.values())

    # Check if we can make a larger island by converting one water cell
    max_with_conversion = max_island

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '0':
                # Try converting this cell to land
                neighbor_ids = set()
                for dr, dc in [(0,1), (0,-1), (1,0), (-1,0)]:
                    nr, nc = r + dr, c + dc
                    if 0 <= nr < rows and 0 <= nc < cols and island_id[nr][nc] > 0:
                        neighbor_ids.add(island_id[nr][nc])

                new_size = 1  # The converted cell itself
                for nid in neighbor_ids:
                    new_size += island_sizes[nid]

                max_with_conversion = max(max_with_conversion, new_size)

    return max_with_conversion
```

**Trace:**

```
grid = [
  [1, 1, 0],
  [1, 1, 0],
  [0, 0, 1],
  [0, 0, 0]
]

Step 1: Find islands with IDs
- BFS from (0,0): island 1, size 4 (cells: (0,0), (0,1), (1,0), (1,1))
- BFS from (2,2): island 2, size 1

Step 2: Check water cells
- Cell (0,2): neighbors are island 1 → size = 1 + 4 = 5
- Cell (2,0): neighbors are None → size = 1
- Cell (2,1): neighbors are None → size = 1
- Cell (2,3): doesn't exist
- Cell (3,0): neighbors are None → size = 1
- Cell (3,1): neighbors are None → size = 1
- Cell (3,2): neighbors are island 2 → size = 1 + 1 = 2

Max = max(4, 5) = 5
```

**Time complexity:** O(rows × cols) — each cell visited a constant number of times
**Space complexity:** O(rows × cols) for island_id array and queue

**Variants:**
- Island perimeters
- Number of closed islands (islands not touching boundary)
- Number of enclaves (land cells that cannot reach boundary)

---

## 5. Rotting Oranges — Multi-Source BFS

**Problem:** Given a grid where each cell contains a fresh orange (2), rotten orange (1), or empty (0). In each minute, rotten oranges contaminate adjacent fresh oranges (up, down, left, right). Find the minimum minutes required for all oranges to rot. If impossible, return -1.

**Key insight:** This is a multi-source BFS problem — start from ALL rotten oranges simultaneously. This is essentially a "spread of infection" problem.

```python
from collections import deque

def oranges_rotting(grid):
    """
    Find minimum minutes for all oranges to rot using multi-source BFS.
    """
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh_count = 0

    # Initialize: find all rotten oranges and count fresh oranges
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c, 0))  # Include time in queue
            elif grid[r][c] == 1:
                fresh_count += 1

    if fresh_count == 0:
        return 0  # No fresh oranges to rot

    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]
    minutes = 0

    while queue:
        r, c, time = queue.popleft()
        minutes = time  # Track the last processing time

        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                grid[nr][nc] = 2  # Rot this orange
                fresh_count -= 1
                queue.append((nr, nc, time + 1))

    return minutes if fresh_count == 0 else -1
```

**Trace:**

```
grid = [
  [2, 1, 1],
  [1, 1, 0],
  [0, 1, 1]
]

Initial queue: [(0,0,0)] — one rotten orange at (0,0)
fresh_count = 5

Minute 0:
  Process (0,0): rot neighbors at (0,1) and (1,0)
  Queue after: [(0,1,1), (1,0,1)]
  grid now:
  [2, 2, 1]
  [2, 1, 0]
  [0, 1, 1]

Minute 1:
  Process (0,1): rot neighbor (0,2)
    Queue: [(1,0,1), (0,2,2)]
  Process (1,0): rot neighbor (2,0)
    Queue: [(0,2,2), (2,0,2)]
  grid now:
  [2, 2, 2]
  [2, 1, 0]
  [0, 1, 1]

Minute 2:
  Process (0,2): no fresh neighbors
  Process (2,0): no fresh neighbors
  grid now:
  [2, 2, 2]
  [2, 2, 0]
  [2, 1, 1]

fresh_count = 2 (cells (1,2) and (2,1))

Minute 3:
  Process (1,2): no fresh neighbors (0 at (1,2))
  Process (2,1): rot neighbor (2,2)
    Queue: [(2,2,3)]
  grid now:
  [2, 2, 2]
  [2, 2, 0]
  [2, 2, 2]

Minute 4:
  Process (2,2): no fresh neighbors
  fresh_count = 0 → Done!

Result: 4 minutes
```

**Key points:**
- Multi-source BFS because multiple oranges rot simultaneously
- Time is stored in the queue, not tracked separately
- If any fresh oranges remain after BFS finishes, they're unreachable → return -1

**Why not DFS?** Because BFS naturally handles the "simultaneous spread" — all sources at distance d contaminate at the same time d. DFS would need careful handling to avoid processing sequentially and getting wrong times.

**Time complexity:** O(rows × cols) — each cell visited at most once
**Space complexity:** O(rows × cols) worst case for the queue

---

## 6. Word Ladder

**Problem:** Given a start word, end word, and a dictionary of words, find the shortest transformation sequence length where:
- Each transformation changes exactly one character
- Each intermediate word must be in the dictionary
- Start and end words are in the dictionary

**Example:** start = "hit", end = "cog", dict = ["hot","dot","dog","lot","log","cog"]
Answer: 5 (hit → hot → dot → dog → cog)

**Approach 1: BFS**

```python
from collections import deque

def word_ladder(start, end, word_list):
    """
    Find shortest transformation sequence using BFS.
    Returns length of shortest sequence.
    """
    word_set = set(word_list)
    if end not in word_set:
        return 0

    queue = deque([(start, 1)])  # (word, sequence_length)
    visited = {start}

    while queue:
        word, length = queue.popleft()

        if word == end:
            return length

        # Generate all possible transformations
        word_chars = list(word)
        for i in range(len(word)):
            original_char = word_chars[i]

            for c in 'abcdefghijklmnopqrstuvwxyz':
                if c == original_char:
                    continue

                word_chars[i] = c
                new_word = ''.join(word_chars)

                if new_word in word_set and new_word not in visited:
                    visited.add(new_word)
                    queue.append((new_word, length + 1))

            word_chars[i] = original_char  # Restore

    return 0  # No transformation possible
```

**Optimization: Pre-compute neighbors**

```python
def word_ladder_optimized(start, end, word_list):
    """
    Optimized BFS using wildcard patterns to find neighbors.
    For each word, generate all wildcard patterns like h_t, _it, hi-
    All words matching the same pattern are neighbors.
    """
    word_set = set(word_list)
    if end not in word_set:
        return 0

    # Build adjacency: pattern -> [words]
    # For "hot": "*ot", "h*t", "ho*"
    pattern_to_words = {}
    for word in word_set:
        for i in range(len(word)):
            pattern = word[:i] + '*' + word[i+1:]
            if pattern not in pattern_to_words:
                pattern_to_words[pattern] = []
            pattern_to_words[pattern].append(word)

    queue = deque([(start, 1)])
    visited = {start}
    result = 0

    while queue:
        word, length = queue.popleft()

        if word == end:
            return length

        # Generate patterns for current word
        for i in range(len(word)):
            pattern = word[:i] + '*' + word[i+1:]

            for neighbor in pattern_to_words.get(pattern, []):
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append((neighbor, length + 1))

        # Clear this pattern to avoid re-processing
        # (optional optimization)

    return 0
```

**Trace:**

```
start = "hit", end = "cog", word_list = ["hot","dot","dog","lot","log","cog"]

Level 0: ["hit"]
  Length = 1

Level 1: Generate from "hit" (change one char at a time):
  "hot" (change 'i' to 'o') → valid, add to queue
  Length = 2
  Queue: ["hot"]

Level 2: Process "hot"
  Transformations:
    "dot" (change 'h' to 'd') → valid
    "lot" (change 'h' to 'l') → valid
  Queue: ["dot", "lot"]

Level 3: Process "dot"
  Transformations:
    "dog" (change 't' to 'g') → valid
  Queue: ["lot", "dog"]

Level 4: Process "lot"
  Transformations:
    "log" (change 't' to 'g') → valid
  Queue: ["dog", "log"]

Level 5: Process "dog"
  Transformations:
    "cog" (change 'd' to 'c') → valid! Found end.
  Return 5

Level 6: Process "log"
  "cog" is already found, skip or would give same result.
```

**Bidirectional BFS for optimization:**

```python
def word_ladder_bidirectional(start, end, word_list):
    """
    Bidirectional BFS: search from both ends simultaneously.
    Much faster for large dictionaries.
    """
    word_set = set(word_list)
    if end not in word_set:
        return 0

    begin_set = {start}
    end_set = {end}
    visited = {start, end}

    word_len = len(start)
    count = 2  # Both start and end

    while begin_set and end_set:
        # Always expand the smaller set
        if len(begin_set) > len(end_set):
            begin_set, end_set = end_set, begin_set

        new_begin = set()
        count += 1

        for word in begin_set:
            for i in range(word_len):
                for c in 'abcdefghijklmnopqrstuvwxyz':
                    if c == word[i]:
                        continue

                    new_word = word[:i] + c + word[i+1:]

                    if new_word in end_set:
                        return count

                    if new_word in word_set and new_word not in visited:
                        new_begin.add(new_word)
                        visited.add(new_word)

        begin_set = new_begin

    return 0
```

**Time complexity:**
- Standard BFS: O(N × L × 26) where N is dictionary size, L is word length
- Optimized with patterns: O(N × L) to build map, then O(N × L) to traverse
- Bidirectional: O(√N × L × 26) typically

**Space complexity:** O(N × L) for the word set and adjacency structures

---

## 7. DevOps Angle — Dependency Resolution, Service Discovery

### Dependency Resolution

Package managers (pip, npm, cargo) need to resolve dependencies — ensuring compatible versions are installed while respecting version constraints. This is a graph problem.

**Building a dependency graph:**

```python
from collections import defaultdict, deque

class DependencyResolver:
    """
    Resolve package dependencies with version constraints.
    Detects cycles and unreachable packages.
    """

    def __init__(self):
        self.graph = defaultdict(list)  # package -> [dependencies]
        self.packages = {}  # package -> version

    def add_package(self, name, version, dependencies=None):
        self.packages[name] = version
        if dependencies:
            for dep_name, version_constraint in dependencies:
                self.graph[name].append((dep_name, version_constraint))

    def resolve(self):
        """
        Resolve all dependencies in topological order.
        Returns list of packages in installation order.
        """
        in_degree = defaultdict(int)
        all_packages = set(self.packages.keys())

        # Initialize in-degrees
        for package in all_packages:
            for dep, _ in self.graph[package]:
                in_degree[dep] += 1

        # Start with packages that have no dependencies
        queue = deque([p for p in all_packages if in_degree[p] == 0])
        resolved = []

        while queue:
            package = queue.popleft()
            resolved.append(package)

            # Reduce in-degree for packages that depend on this
            for dependent in self._get_dependents(package):
                in_degree[dependent] -= 1
                if in_degree[dependent] == 0:
                    queue.append(dependent)

        return resolved, len(resolved) == len(all_packages)

    def _get_dependents(self, package):
        """Find all packages that depend on this package."""
        dependents = []
        for pkg, deps in self.graph.items():
            for dep_name, _ in deps:
                if dep_name == package:
                    dependents.append(pkg)
        return dependents

    def detect_cycles(self):
        """
        Detect if there are any circular dependencies.
        Uses DFS with three-color marking.
        """
        WHITE, GRAY, BLACK = 0, 1, 2
        color = {pkg: WHITE for pkg in self.packages}

        def dfs(package):
            color[package] = GRAY

            for dep, _ in self.graph[package]:
                if color[dep] == GRAY:
                    return True  # Back edge = cycle
                if color[dep] == WHITE and dfs(dep):
                    return True

            color[package] = BLACK
            return False

        for package in self.packages:
            if color[package] == WHITE:
                if dfs(package):
                    return True

        return False
```

**Usage example:**

```python
resolver = DependencyResolver()
resolver.add_package("app", "1.0.0", [
    ("web-server", "^2.0.0"),
    ("auth", "^1.5.0")
])
resolver.add_package("web-server", "2.1.0", [
    ("http-lib", "^3.0.0")
])
resolver.add_package("auth", "1.5.2", [
    ("http-lib", "^3.0.0"),
    ("crypto", "^1.2.0")
])
resolver.add_package("http-lib", "3.1.0")
resolver.add_package("crypto", "1.2.1")

order, success = resolver.resolve()
print(f"Install order: {order}")
print(f"No cycles: {success}")
```

### Service Discovery

In microservices, services need to discover each other. This can be modeled as a graph traversal problem.

**Service mesh discovery:**

```python
from collections import defaultdict, deque

class ServiceRegistry:
    """
    Service registry with dependency-based discovery.
    Supports both direct and circuit-breaker patterns.
    """

    def __init__(self):
        self.services = {}  # service_name -> service_info
        self.dependencies = defaultdict(list)  # service -> [depends_on]
        self.dependents = defaultdict(list)  # service -> [depended_by]

    def register(self, name, address, depends_on=None):
        self.services[name] = {
            'address': address,
            'healthy': True,
            'last_heartbeat': None
        }
        if depends_on:
            for dep in depends_on:
                self.dependencies[name].append(dep)
                self.dependents[dep].append(name)

    def find_path(self, source, target):
        """
        Find service dependency path from source to target.
        BFS for shortest dependency chain.
        """
        if source not in self.services or target not in self.services:
            return None

        visited = {source}
        queue = deque([(source, [source])])

        while queue:
            service, path = queue.popleft()

            if service == target:
                return path

            for dep in self.dependencies[service]:
                if dep not in visited:
                    visited.add(dep)
                    queue.append((dep, path + [dep]))

        return None  # No path exists

    def get_all_dependents(self, service):
        """
        Find all services that depend (directly or transitively) on this service.
        BFS from service following dependents.
        """
        visited = {service}
        queue = deque([service])
        result = []

        while queue:
            svc = queue.popleft()
            for dependent in self.dependents[svc]:
                if dependent not in visited:
                    visited.add(dependent)
                    result.append(dependent)
                    queue.append(dependent)

        return result

    def topological_deploy_order(self):
        """
        Return deployment order respecting dependencies.
        Services with no dependencies are deployed first.
        """
        in_degree = defaultdict(int)
        all_services = set(self.services.keys())

        for service in all_services:
            for dep in self.dependencies[service]:
                in_degree[dep] += 1

        queue = deque([s for s in all_services if in_degree[s] == 0])
        order = []

        while queue:
            service = queue.popleft()
            order.append(service)

            for dependent in self.dependents[service]:
                in_degree[dependent] -= 1
                if in_degree[dependent] == 0:
                    queue.append(dependent)

        return order, len(order) == len(all_services)
```

**Circuit breaker with graph traversal:**

```python
class CircuitBreaker:
    """
    Track service health and determine circuit breaker state
    using graph properties.
    """

    def __init__(self):
        self.service_states = {}  # service -> 'closed', 'open', 'half-open'
        self.failure_counts = defaultdict(int)
        self.success_counts = defaultdict(int)
        self.threshold = 5  # failures before opening

    def record_success(self, service):
        self.success_counts[service] += 1
        if self.service_states.get(service) == 'half-open':
            if self.success_counts[service] >= 3:
                self.service_states[service] = 'closed'
                self.failure_counts[service] = 0

    def record_failure(self, service):
        self.failure_counts[service] += 1
        if self.failure_counts[service] >= self.threshold:
            self.service_states[service] = 'open'

    def is_available(self, service):
        state = self.service_states.get(service, 'closed')
        return state == 'closed' or state == 'half-open'

    def propagate_failure(self, failed_service):
        """
        When a service fails, check if any dependent services
        should also open their circuit breakers (cascade failure).
        """
        # Get all services that depend on failed_service
        # Using service registry's get_all_dependents
        # For simplicity, marking them as potentially affected
        pass

    def reset_circuit(self, service):
        self.service_states[service] = 'half-open'
        self.success_counts[service] = 0
```

### Load Balancer with Least Connections

```python
from collections import deque

class LoadBalancer:
    """
    Simple load balancer using weighted least-connections algorithm.
    Models service discovery as graph traversal to find healthy backends.
    """

    def __init__(self):
        self.backends = {}  # backend_id -> {address, weight, active_connections}
        self.health_checks = {}  # backend_id -> [last_n_results]

    def add_backend(self, backend_id, address, weight=1):
        self.backends[backend_id] = {
            'address': address,
            'weight': weight,
            'active_connections': 0
        }

    def remove_backend(self, backend_id):
        if backend_id in self.backends:
            del self.backends[backend_id]

    def get_backend(self):
        """
        Get the backend with least connections (normalized by weight).
        BFS-like selection from available backends.
        """
        available = [
            bid for bid, info in self.backends.items()
            if info['active_connections'] < 100  # max connections
        ]

        if not available:
            return None

        # Select backend with minimum (connections / weight)
        best_backend = min(
            available,
            key=lambda bid: self.backends[bid]['active_connections'] / self.backends[bid]['weight']
        )

        self.backends[best_backend]['active_connections'] += 1
        return self.backends[best_backend]['address']

    def release_backend(self, backend_id):
        if backend_id in self.backends:
            self.backends[backend_id]['active_connections'] -= 1

    def record_health_check(self, backend_id, healthy):
        """
        Track health history and potentially remove unhealthy backends.
        """
        if backend_id not in self.health_checks:
            self.health_checks[backend_id] = deque(maxlen=10)

        self.health_checks[backend_id].append(healthy)

        # If more than 50% failures in last 10 checks, remove
        recent = list(self.health_checks[backend_id])
        failures = recent.count(False)
        if failures > 5:
            # Don't serve traffic to this backend
            self.backends[backend_id]['active_connections'] = float('inf')
```

### Kubernetes-Style Replica Scheduling

```python
def schedule_pods(pods, nodes, constraints):
    """
    Schedule pods across nodes respecting constraints.
    Uses backtracking to find valid assignments.
    """
    results = []

    def backtrack(pod_index, assignments):
        if pod_index == len(pods):
            results.append(dict(assignments))
            return

        pod = pods[pod_index]
        for node in nodes:
            if is_valid_assignment(pod, node, assignments, constraints):
                assignments[node] = assignments.get(node, []) + [pod]
                backtrack(pod_index + 1, assignments)
                assignments[node].pop()

    def is_valid_assignment(pod, node, assignments, constraints):
        # Check node has enough resources
        if node_resources[node]['cpu'] < pod['cpu']:
            return False
        if node_resources[node]['memory'] < pod['memory']:
            return False

        # Check affinity constraints
        # Check anti-affinity constraints
        # Check zone constraints

        return True

    backtrack(0, {})
    return results
```

### Graph Problems in DevOps: Summary

| Problem | Graph Approach | Use Case |
|---|---|---|
| Package dependencies | Topological sort, cycle detection | pip install, npm install |
| Service discovery | BFS for path finding | Microservice communication |
| Deployment ordering | Topological sort | CI/CD pipelines |
| Circuit breaker | Graph propagation | Fault tolerance |
| Load balancing | Min-connection selection | Traffic distribution |
| Pod scheduling | Backtracking with constraints | Kubernetes scheduling |

The core graph algorithms (BFS, DFS, topological sort, cycle detection) directly apply to these infrastructure problems. Understanding the algorithmic patterns makes these systems intuitive to design and debug.