# Topological Sort

## 1. DAG and Topological Order

A **Directed Acyclic Graph (DAG)** is a directed graph with no cycles. This property is critical because it means you can order all vertices in a line such that every edge goes from earlier to later in the order — a **topological ordering**.

**Topological order**: A ordering `v1, v2, ..., vn` of vertices such that for every edge `(u, v)`, `u` comes before `v` in the order. Equivalently, all edges point "forward" in the order.

**Why it matters**: Many real-world systems describe dependencies as DAGs:
- Build systems: file A depends on file B (compile B first)
- Task scheduling: task X must complete before task Y starts
- Package installation: package P requires package Q installed first
- Course prerequisites: CS101 must be taken before CS201

**When a DAG has no topological order**: Actually by definition, every DAG has at least one topological order. A graph has a topological order **iff** it is a DAG. This is a fundamental theorem and is also the basis of cycle detection.

**How to verify**: Run topological sort; if you cannot place all vertices in order, there's a cycle. This is the core of cycle detection in directed graphs.

**Properties of DAGs**:
- At least one vertex with in-degree 0 (source) — can't be reached from any other vertex
- At least one vertex with out-degree 0 (sink) — no outgoing edges
- Can have multiple valid topological orders — not unique

## 2. Kahn's Algorithm (BFS-Based)

Kahn's algorithm is the most intuitive topological sort: repeatedly remove vertices with in-degree 0 (sources) and add them to the order. When you remove a vertex, you also reduce the in-degree of its neighbors.

**Algorithm**:
1. Compute in-degree for all vertices
2. Initialize a queue with all vertices of in-degree 0
3. While queue is not empty:
   - Dequeue vertex `v`, add to topological order
   - For each neighbor `u` of `v`:
     - Reduce `u`'s in-degree by 1
     - If `u`'s in-degree becomes 0, enqueue `u`
4. If processed all vertices → valid topological order
5. If some vertices remain unprocessed → cycle detected

**Why it works**: Vertices with in-degree 0 have no incoming edges, so all their prerequisites are satisfied. Removing them can't create a cycle because we're only removing sources. The invariant: at each step, every vertex in the queue has all its prerequisites already removed.

```python
from collections import defaultdict, deque

def kahn_topological_sort(num_vertices, edges):
    """
    Kahn's algorithm for topological sort.
    num_vertices: number of vertices (0 to num_vertices-1)
    edges: list of (u, v) directed edges from u to v
    Returns: topological order list, or [] if cycle exists
    """
    graph = defaultdict(list)
    in_degree = [0] * num_vertices
    
    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1
    
    queue = deque([v for v in range(num_vertices) if in_degree[v] == 0])
    topological_order = []
    
    while queue:
        v = queue.popleft()
        topological_order.append(v)
        for neighbor in graph[v]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    if len(topological_order) == num_vertices:
        return topological_order
    else:
        return []  # cycle detected
```

**Time**: O(V + E) — each vertex processed once, each edge examined once
**Space**: O(V) for in-degree array, queue, and order

**Cycle detection**: If the graph has a cycle, no vertex in the cycle ever reaches in-degree 0. So the algorithm will process fewer than V vertices and we detect a cycle.

**Handling disconnected components**: Vertices with no incoming or outgoing edges still get processed — they have in-degree 0 at start if no edges point to them. All components get ordered.

## 3. DFS-Based Topological Sort

The DFS approach uses the call stack to establish ordering. When you finish exploring a vertex (all its neighbors are processed), you add it to the result. Then reverse the result.

**Insight**: In a DAG, if you do DFS and add a vertex to the result after exploring all its outgoing edges, the result (reversed) is a valid topological order. Why? Because every edge `(u, v)` is explored when DFS visits `u`; `v` is recursively explored before `u` is added to result. So `v` appears before `u` in the result, which means `u` appears before `v` after reversal.

```python
def dfs_topological_sort(num_vertices, edges):
    """
    DFS-based topological sort.
    Returns: topological order list (empty if cycle exists)
    """
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
    
    # 0 = unvisited, 1 = in-progress (on stack), 2 = done
    state = [0] * num_vertices
    result = []
    
    def dfs(v):
        if state[v] == 1:  # back edge = cycle
            return False
        if state[v] == 2:  # already processed
            return True
        state[v] = 1  # mark in-progress
        for neighbor in graph[v]:
            if not dfs(neighbor):
                return False
        state[v] = 2  # mark done
        result.append(v)  # add after exploring all neighbors
        return True
    
    for v in range(num_vertices):
        if state[v] == 0:
            if not dfs(v):
                return []  # cycle detected
    
    return result[::-1]  # reverse for topological order
```

**Time**: O(V + E), **Space**: O(V) for recursion stack + result

**Cycle detection with DFS**: If during DFS you encounter a vertex that's still `in-progress` (on the current DFS stack), you found a back edge — a cycle. This is how you detect cycles in directed graphs.

**Why reverse?**: When `dfs(v)` finishes, `v` is added to result. All vertices that `v` can reach are already in result before `v`. So when we reverse, vertices that need to come first (no incoming edges) end up at the front.

**Comparison with Kahn's**:
- Kahn's is iterative, easier to understand, good for counting in-degrees
- DFS-based is recursive, elegant for cycle detection, natural extension to strongly connected components (Tarjan's algorithm)
- Both are O(V + E); choice depends on preference and problem context

## 4. Course Schedule (Cycle Detection)

**Problem**: There are `numCourses` courses labeled 0 to `numCourses-1`. Some courses have prerequisites given as pairs `[a, b]` meaning you must take course `b` before course `a`. Is it possible to finish all courses?

**Analysis**: Build a directed graph where edge `b -> a` means "take b before a". Then check for cycles. If a cycle exists, it's impossible to complete all courses.

**Kahn's approach**:
```python
def can_finish_courses(numCourses, prerequisites):
    graph = defaultdict(list)
    in_degree = [0] * numCourses
    
    for dest, src in prerequisites:  # src must be taken before dest
        graph[src].append(dest)
        in_degree[dest] += 1
    
    queue = deque([c for c in range(numCourses) if in_degree[c] == 0])
    count = 0
    
    while queue:
        course = queue.popleft()
        count += 1
        for neighbor in graph[course]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return count == numCourses
```

**DFS approach**:
```python
def can_finish_courses_dfs(numCourses, prerequisites):
    graph = defaultdict(list)
    for dest, src in prerequisites:
        graph[src].append(dest)
    
    state = [0] * numCourses  # 0=unvisited, 1=visiting, 2=done
    
    def dfs(course):
        if state[course] == 1:  # cycle
            return False
        if state[course] == 2:  # already done
            return True
        state[course] = 1
        for neighbor in graph[course]:
            if not dfs(neighbor):
                return False
        state[course] = 2
        return True
    
    for course in range(numCourses):
        if state[course] == 0:
            if not dfs(course):
                return False
    return True
```

**Both O(V + E)**. The DFS approach naturally identifies a cycle by finding a back edge. Kahn's approach detects a cycle by having unprocessed vertices remaining when the queue empties.

**Variation — Find any valid course order**:
```python
def find_order(numCourses, prerequisites):
    graph = defaultdict(list)
    in_degree = [0] * numCourses
    for dest, src in prerequisites:
        graph[src].append(dest)
        in_degree[dest] += 1
    
    queue = deque([c for c in range(numCourses) if in_degree[c] == 0])
    order = []
    
    while queue:
        course = queue.popleft()
        order.append(course)
        for neighbor in graph[course]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    return order if len(order) == numCourses else []
```

This returns an empty list if a cycle exists (impossible order). Otherwise returns one valid ordering.

## 5. Alien Dictionary (Harder Topological Sort)

**Problem**: Given a sorted dictionary of alien language words (sorted according to a new alphabetical order), deduce the alphabet order.

**Example**: Words = ["wrt", "wrf", "er", "ett", "rftr"] → output: "wertf"
- "wrt" comes before "wrf" → 't' < 'f'
- "wrf" comes before "er" → 'w' < 'e'
- "er" comes before "ett" → 'r' < 't'
- etc.

**Analysis**: Compare adjacent words to find character ordering constraints. Build a directed graph where an edge `u -> v` means character `u` comes before `v`. Then run topological sort.

**Algorithm**:
1. Compare each adjacent pair of words: find first position where they differ
   - Add edge: `word[i][diff] < word[i+1][diff]`
2. Build graph and in-degree map for all unique characters
3. Run Kahn's algorithm
4. Check for cycles and that all characters are included

```python
def alien_dictionary(words):
    # Build graph
    graph = defaultdict(set)
    in_degree = {}
    
    # Initialize all characters
    for word in words:
        for c in word:
            in_degree[c] = 0
    
    # Find ordering constraints from adjacent words
    for i in range(len(words) - 1):
        w1, w2 = words[i], words[i + 1]
        # Find first difference
        j = 0
        while j < min(len(w1), len(w2)) and w1[j] == w2[j]:
            j += 1
        if j < min(len(w1), len(w2)):
            # w1[j] comes before w2[j]
            u, v = w1[j], w2[j]
            if v not in graph[u]:
                graph[u].add(v)
                in_degree[v] += 1
    
    # Kahn's algorithm
    queue = deque([c for c in in_degree if in_degree[c] == 0])
    result = []
    
    while queue:
        if len(queue) > 1:
            # Multiple possible orders, can't determine unique sequence
            # This isn't necessarily an error; just means ambiguity
            pass
        c = queue.popleft()
        result.append(c)
        for neighbor in graph[c]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)
    
    if len(result) != len(in_degree):
        return ""  # cycle detected — invalid dictionary
    
    return ''.join(result)
```

**Edge cases**:
- Words like ["abc", "ab"] — "abc" comes before "ab" but shorter word comes first. This is invalid because "ab" is a prefix of "abc" and should come after. Detect this and return empty string.
- Multiple valid orderings (ambiguous letters not constrained by any comparison) — the algorithm handles this but the result depends on queue order.
- Cycle detection — if constraints conflict (e.g., 'a' < 'b' and 'b' < 'a'), the graph has a cycle and we return empty.

**Time**: O(N + C) where N = total characters in all words, C = unique characters.

## 6. Build Order (Parallel Builds)

**Problem**: Given a set of projects and dependencies (project A depends on B, meaning B must be built before A), find an order in which to build all projects. If some dependencies form a cycle, report it.

**Example**: Projects = [A, B, C, D, E, F], Dependencies = [(A, D), (F, B), (D, F), (E, C), (B, A)] — find build order. The dependencies graph must be acyclic.

This is directly the topological sort problem. The Kahn's algorithm result is a valid build order.

```python
def find_build_order(projects, dependencies):
    """
    projects: list of project names
    dependencies: list of (project, dependency) where dependency must be built first
    Returns: valid build order, or [] if cycle exists
    """
    graph = defaultdict(list)
    in_degree = {p: 0 for p in projects}
    
    for proj, dep in dependencies:
        graph[dep].append(proj)  # dep -> proj (dep must come before proj)
        in_degree[proj] += 1
    
    queue = deque([p for p in projects if in_degree[p] == 0])
    build_order = []
    
    while queue:
        project = queue.popleft()
        build_order.append(project)
        for dependent in graph[project]:
            in_degree[dependent] -= 1
            if in_degree[dependent] == 0:
                queue.append(dependent)
    
    return build_order if len(build_order) == len(projects) else []
```

**Parallel builds**: In real build systems (Make, Bazel, Gradle), you want to maximize parallelism. The topological order gives you the "levels" — projects at the same level (no dependencies between them) can be built in parallel.

```python
def parallel_build_order(projects, dependencies):
    """
    Returns build order grouped by parallelizable levels.
    """
    graph = defaultdict(list)
    in_degree = {p: 0 for p in projects}
    
    for proj, dep in dependencies:
        graph[dep].append(proj)
        in_degree[proj] += 1
    
    levels = []
    remaining = set(projects)
    
    while remaining:
        # Find all projects with zero in-degree (ready to build)
        current_level = [p for p in remaining if in_degree[p] == 0]
        if not current_level:
            return []  # cycle
        levels.append(current_level)
        for project in current_level:
            remaining.remove(project)
            for dependent in graph[project]:
                in_degree[dependent] -= 1
    
    return levels
```

**Example**: If level 0 has [A, B], level 1 has [C], level 2 has [D], then:
- Build A and B in parallel
- After both finish, build C
- After C finishes, build D

This is exactly what Bazel does with its action graph — it schedules independent build steps simultaneously.

## 7. DevOps Angle — CI/CD Pipelines and Dependency Resolution

### Build Pipeline Scheduling

**Scenario**: Your CI/CD pipeline has stages: lint, test, build, deploy. Each stage has dependencies — you can't run tests until lint passes, can't deploy until build passes. Stages within a level can run in parallel (e.g., unit tests and integration tests might both depend only on lint).

**Implementation**: Build a DAG of pipeline stages, run Kahn's algorithm:

```python
def ci_pipeline_schedule(stages):
    """
    stages: dict {stage_name: {'deps': [dep_names], 'duration': seconds}}
    Returns: ordered schedule with parallelization hints
    """
    # Build adjacency list and in-degree
    graph = defaultdict(list)
    in_degree = {}
    duration = {}
    
    for name, config in stages.items():
        in_degree[name] = len(config['deps'])
        duration[name] = config['duration']
        for dep in config['deps']:
            graph[dep].append(name)
    
    # Find all levels (stages that can run in parallel)
    levels = []
    remaining = set(stages.keys())
    
    while remaining:
        # All stages with zero in-degree can run in parallel
        current = [s for s in remaining if in_degree[s] == 0]
        if not current:
            return []  # cycle detected
        levels.append(current)
        for stage in current:
            remaining.remove(stage)
            for dependent in graph[stage]:
                in_degree[dependent] -= 1
    
    return levels
```

**Execution time**: If level i has parallel stages with max duration `d_i`, total pipeline time = sum of `d_i` across levels (critical path). Stages not on critical path can be delayed without affecting total time.

### Docker Image Layer Resolution

**Scenario**: Docker images have layers with dependencies (base image → custom layer 1 → custom layer 2). When building an image, you need to determine the correct order to build/pull layers. A cycle in layer dependencies means the image cannot be built.

```python
def resolve_docker_layers(layers):
    """
    layers: list of {'id': str, 'base': str or None}
    Returns: build order list, or [] if cycle exists
    """
    graph = defaultdict(list)
    in_degree = {}
    
    for layer in layers:
        layer_id = layer['id']
        if layer_id not in in_degree:
            in_degree[layer_id] = 0
        if layer['base']:
            if layer['base'] not in in_degree:
                in_degree[layer['base']] = 0
            graph[layer['base']].append(layer_id)
            in_degree[layer_id] += 1
    
    queue = deque([lid for lid in in_degree if in_degree[lid] == 0])
    order = []
    
    while queue:
        layer = queue.popleft()
        order.append(layer)
        for dependent in graph[layer]:
            in_degree[dependent] -= 1
            if in_degree[dependent] == 0:
                queue.append(dependent)
    
    return order if len(order) == len(layers) else []
```

This is topological sort exactly — if the Docker file has circular dependencies (FROM that depends on itself through multiple stages), the algorithm returns empty and you know the Dockerfile is invalid.

### Kubernetes Pod Scheduling with Dependencies

**Scenario**: You have a multi-tier application: web server pods depend on API pods, which depend on database pods. Kubernetes needs to start them in order. You can express this with init containers or separate pod dependency management.

```python
def pod_startup_order(pods):
    """
    pods: list of {'name': str, 'depends_on': [pod_names]}
    Returns: startup sequence respecting dependencies
    """
    graph = defaultdict(list)
    in_degree = {}
    
    for pod in pods:
        in_degree[pod['name']] = len(pod['depends_on'])
        for dep in pod['depends_on']:
            graph[dep].append(pod['name'])
    
    queue = deque([p for p in in_degree if in_degree[p] == 0])
    startup_order = []
    
    while queue:
        pod_name = queue.popleft()
        startup_order.append(pod_name)
        for dependent in graph[pod_name]:
            in_degree[dependent] -= 1
            if in_degree[dependent] == 0:
                queue.append(dependent)
    
    return startup_order if len(startup_order) == len(pods) else []
```

### Infrastructure-as-Code Dependency Resolution

**Scenario**: Your Terraform/Pulumi/Arm template has resources with implicit dependencies (e.g., security group must exist before VM creation). These tools build a dependency graph internally and use topological ordering to plan apply operations.

```python
def terraform_apply_order(resources):
    """
    resources: list of {'name': str, 'depends_on': [resource_names]}
    Returns: apply order that respects dependencies
    """
    graph = defaultdict(list)
    in_degree = {}
    
    for res in resources:
        in_degree[res['name']] = len(res['depends_on'])
        for dep in res['depends_on']:
            graph[dep].append(res['name'])
    
    queue = deque([r for r in in_degree if in_degree[r] == 0])
    apply_order = []
    
    while queue:
        res = queue.popleft()
        apply_order.append(res)
        for dependent in graph[res]:
            in_degree[dependent] -= 1
            if in_degree[dependent] == 0:
                queue.append(dependent)
    
    return apply_order
```

### Detecting Circular Dependencies in Microservices

**Scenario**: Microservices often declare dependencies via service mesh configs or deployment manifests. A circular dependency (A → B → C → A) means your system can't start — it's a deployment anti-pattern.

```python
def detect_circular_deps(services):
    """
    services: dict {service: [dependent services]}
    Returns: True if cycle exists, False otherwise
    """
    WHITE, GREY, BLACK = 0, 1, 2
    state = {s: WHITE for s in services}
    
    def dfs(service):
        state[service] = GREY
        for dep in services[service]:
            if state[dep] == GREY:
                return True  # back edge = cycle
            if state[dep] == WHITE and dfs(dep):
                return True
        state[service] = BLACK
        return False
    
    for service in services:
        if state[service] == WHITE and dfs(service):
            return True
    return False
```

This is DFS-based cycle detection on the service dependency graph. If it returns True, your microservices have a circular dependency that will cause startup failures.

### Package Manager Dependency Resolution

**Scenario**: `pip`, `npm`, `apt` all need to resolve package dependencies. A package requiring version 1.0 of another package, which requires version 2.0 of something else, forms a dependency DAG. Circular dependencies (A requires B requires A) are impossible and must be detected.

The topological sort algorithm is exactly what package managers use internally to determine install order. This is why Python's `pip` can fail with "Cannot resolve dependency cycle" errors.

### Detecting Configuration Drift with Topological Comparison

**Scenario**: Your desired infrastructure state (Terraform plan) vs. actual state (current AWS resources) forms two DAGs. If they differ in topological ordering of apply steps, you have configuration drift.

This is getting into LCS territory (stage3 dynamic programming), but the topological structure helps identify which resources are affected by a given change. If you change resource A, only resources that depend on A (directly or transitively) need to be updated.

### Summary Table

| Topological Sort Use Case | DevOps Application |
|---------------------------|---------------------|
| Kahn's algorithm | Build pipeline scheduling |
| DFS-based | Cycle detection in service dependencies |
| Level-based grouping | Parallel build stages |
| Alien dictionary pattern | Package version ordering |
| Build order | Docker layer resolution |
| Cycle detection | Circular dependency prevention in microservices |

### Why Topological Sort Matters in DevOps

Every time you run `kubectl apply`, `terraform plan`, `docker build`, or a CI pipeline, you're relying on topological sorting or its variants internally. Understanding the algorithm helps you:

1. **Debug startup failures**: When services fail to start due to dependency issues, you can reason about the ordering problem.
2. **Optimize pipeline speed**: Identifying the parallelization levels tells you exactly how much concurrency is possible.
3. **Detect architectural problems**: Circular dependencies are a code smell — topological sort makes them explicit.
4. **Plan rollouts**: When updating services, the dependency graph tells you the correct order to roll out changes or to roll back if something goes wrong.

### Critical Path Analysis

Once you have the topological order and stage durations, you can compute the critical path — the longest sequence of dependent stages that determines the minimum total time.

```python
def critical_path(levels, stage_durations):
    """
    levels: output from parallel_build_order
    stage_durations: dict {stage_name: duration_seconds}
    Returns: (critical_path_time, critical_path_stages)
    """
    max_duration = 0
    critical_stages = []
    
    for level in levels:
        level_duration = max(stage_durations[s] for s in level)
        if level_duration > max_duration:
            max_duration = level_duration
            critical_stages = level
    
    return max_duration, critical_stages
```

The critical path identifies which stages are bottlenecks. Improving those stages (adding more parallel workers, optimizing duration) is the only way to reduce total pipeline time. Non-critical stages can be delayed without affecting the overall schedule.