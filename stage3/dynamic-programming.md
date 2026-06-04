# Dynamic Programming (DP)

## 1. The Core Idea: Subproblems + Reuse

Dynamic programming is not a single algorithm — it's a **design technique** for problems where the same subproblems get computed repeatedly. The key insight: if you solve each subproblem once and store the result, you avoid exponential blowup from naive recursion.

There are two equivalent ways to implement DP:

- **Top-down (Memoization)**: Start from the original problem, recursively solve subproblems, cache results. You only compute what you need.
- **Bottom-up (Tabulation)**: Identify the smallest subproblems first, fill a table iteratively, build up to the final answer. No recursion overhead.

Both give the same time complexity. The choice depends on the problem structure and your comfort with recursion depth.

The essential conditions for DP to apply:

1. **Optimal substructure** — the optimal solution to the whole problem contains optimal solutions to subproblems within it.
2. **Overlapping subproblems** — the same subproblems arise many times in the recursion tree.

If a problem has optimal substructure but no overlapping subproblems, you still use recursion but without memoization (divide and conquer — e.g., quicksort). When both properties hold, DP saves you.

### What DP Is NOT

DP is not about filling a 2D table for its own sake. The table is a tool for capturing subproblem results. Sometimes the table is 1D, sometimes 2D, sometimes 3D. The dimensions correspond to the parameters that distinguish subproblems.

## 2. Fibonacci — The Canonical DP Example

### Naive Recursion (Exponential)

```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

Time: O(2^n) — each call branches into two, creating an exponential tree.
Space: O(n) — recursion depth.

The problem: `fib(5)` calls `fib(4)` and `fib(3)`. But `fib(3)` is computed twice (once from `fib(5)` path, once from `fib(4)` path). At scale, this is catastrophic.

### Top-Down: Memoization

```python
def fib_memo(n, memo=None):
    if memo is None:
        memo = {}
    if n in memo:
        return memo[n]
    if n <= 1:
        return n
    memo[n] = fib_memo(n - 1, memo) + fib_memo(n - 2, memo)
    return memo[n]
```

Time: O(n) — each `n` computed exactly once and cached.
Space: O(n) for memo dict + O(n) recursion depth.

### Bottom-Up: Tabulation

```python
def fib_tab(n):
    if n <= 1:
        return n
    prev2, prev1 = 0, 1
    for i in range(2, n + 1):
        curr = prev1 + prev2
        prev2 = prev1
        prev1 = curr
    return prev1
```

Time: O(n), Space: O(1) — only two variables needed, no recursion overhead.

This is the optimal solution. Notice we don't need the full table — just the last two computed values. That observation generalizes: sometimes you only need a sliding window of DP state.

### Space-Optimized DP Pattern

```python
def fib_optimized(n):
    """Use O(1) space — only track two previous values."""
    if n <= 1:
        return n
    a, b = 0, 1  # representing fib(i-2) and fib(i-1)
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b
```

The recursion tree pattern with overlapping subproblems is the fundamental reason DP works. Every DP problem will have this structure — identify the recurrence, identify base cases, and build up or tear down.

## 3. 1D DP — Problems on a Line

### Climbing Stairs

**Problem**: You are climbing a staircase with `n` steps. Each time you can climb 1 or 2 steps. How many distinct ways are there to reach the top?

**Analysis**: From step `i`, you can reach step `i+1` or `i+2`. Let `dp[i]` be the number of ways to reach step `i`. Then `dp[i] = dp[i-1] + dp[i-2]` — exactly the Fibonacci recurrence. Base cases: `dp[0] = 1` (one way to stay at ground), `dp[1] = 1` (one way to take a single step).

**Bottom-up**:
```python
def climb_stairs(n):
    if n <= 1:
        return 1
    dp = [0] * (n + 1)
    dp[0], dp[1] = 1, 1
    for i in range(2, n + 1):
        dp[i] = dp[i - 1] + dp[i - 2]
    return dp[n]
```

**Space-optimized**:
```python
def climb_stairs(n):
    if n <= 1:
        return 1
    a, b = 1, 1  # dp[i-2], dp[i-1]
    for _ in range(2, n + 1):
        a, b = b, a + b
    return b
```

**Time**: O(n), **Space**: O(1).

**Why this works**: The recurrence relation only depends on the two previous states — this is a linear recurrence and the DP pattern is identical to Fibonacci.

**Variations**:
- With step sizes `{1, 2, 3}` — recurrence becomes `dp[i] = dp[i-1] + dp[i-2] + dp[i-3]`
- With obstacles: mark `dp[i] = 0` when a step is blocked and propagate zeros

### House Robber

**Problem**: You are a robber planning to rob houses along a street. Each house has a certain amount of money `nums[i]`. You cannot rob two adjacent houses because they are connected by a security system. What is the maximum amount you can rob?

**Analysis**: At house `i`, you have a choice: rob it or skip it.
- If you rob house `i`, you add `nums[i]` to the max from houses up to `i-2` (can't touch `i-1`).
- If you skip house `i`, your max is whatever you had from houses up to `i-1`.

Let `dp[i]` = max money from houses `[0..i]`. Then:
`dp[i] = max(dp[i-1], nums[i] + dp[i-2])`

Base cases: `dp[0] = nums[0]`, `dp[1] = max(nums[0], nums[1])`.

**Bottom-up**:
```python
def rob(nums):
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]
    prev2, prev1 = nums[0], max(nums[0], nums[1])
    for i in range(2, len(nums)):
        curr = max(prev1, nums[i] + prev2)
        prev2, prev1 = prev1, curr
    return prev1
```

**Time**: O(n), **Space**: O(1).

**Space-optimized**: Only two variables needed — `prev2` ( robbing up to i-2) and `prev1` (best up to i-1).

**Intuition**: At each house, we make the locally optimal choice (take max of skipping vs taking current + best-two-houses-ago) which yields the globally optimal solution because the decision only affects the immediate next step's options.

**Variation — House Robber II (circular street)**:
Houses are in a circle, so house 0 and house n-1 cannot both be robbed. Solution: run the linear rob on `nums[0:n-1]` and `nums[1:n]`, take the max.

```python
def rob2(nums):
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]
    return max(rob_linear(nums[:-1]), rob_linear(nums[1:]))

def rob_linear(nums):
    prev2, prev1 = 0, 0
    for num in nums:
        curr = max(prev1, num + prev2)
        prev2, prev1 = prev1, curr
    return curr
```

### Coin Change

**Problem**: Given coin denominations and an amount `amount`, return the minimum number of coins needed to make up that amount. If impossible, return -1. You have infinite coins of each denomination.

**Analysis**: Let `dp[i]` = minimum coins needed to make amount `i`. For each coin `c`, if `i >= c`, then `dp[i] = min(dp[i], dp[i-c] + 1)`. Base case: `dp[0] = 0` (zero coins for amount zero).

This is a **unbounded knapsack** variant — you can use each coin multiple times.

**Bottom-up**:
```python
def coin_change(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for i in range(1, amount + 1):
        for c in coins:
            if c <= i:
                dp[i] = min(dp[i], dp[i - c] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1
```

**Time**: O(amount * len(coins)), **Space**: O(amount).

**Why bottom-up works**: You process amounts in increasing order because each `dp[i-c]` is already computed when `i-c < i`. This is a topological ordering of subproblems — you never need a result that hasn't been computed yet.

**Outputting the coins themselves**:
```python
def coin_change_with_path(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    parent = [-1] * (amount + 1)
    for i in range(1, amount + 1):
        for c in coins:
            if c <= i and dp[i - c] + 1 < dp[i]:
                dp[i] = dp[i - c] + 1
                parent[i] = c
    if dp[amount] == float('inf'):
        return -1
    # reconstruct path
    path = []
    curr = amount
    while curr > 0:
        path.append(parent[curr])
        curr -= parent[curr]
    return path
```

**Relation to BFS**: If you think of each amount as a node and each coin as an edge of weight 1, this is equivalent to BFS on an unweighted graph. The first time you reach `amount`, that's the minimum coins. This alternative approach uses BFS with a queue and a visited set.

## 4. 2D DP — Working on Two Dimensions

### Grid Paths

**Problem**: Given an `m x n` grid, start at top-left `(0,0)` and reach bottom-right `(m-1,n-1)`. You can only move down or right. How many unique paths?

**Analysis**: Let `dp[i][j]` be the number of ways to reach cell `(i,j)`. You can only come from `(i-1,j)` (down) or `(i,j-1)` (right). So `dp[i][j] = dp[i-1][j] + dp[i][j-1]`.

Base cases: `dp[0][0] = 1`. For first row: `dp[0][j] = 1` (only from left). For first column: `dp[i][0] = 1` (only from above).

**Bottom-up**:
```python
def unique_paths(m, n):
    dp = [[0] * n for _ in range(m)]
    for i in range(m):
        for j in range(n):
            if i == 0 or j == 0:
                dp[i][j] = 1
            else:
                dp[i][j] = dp[i-1][j] + dp[i][j-1]
    return dp[m-1][n-1]
```

**Space-optimized**:
```python
def unique_paths(m, n):
    prev = [1] * n  # only need one row
    for i in range(1, m):
        for j in range(1, n):
            prev[j] = prev[j] + prev[j-1]
    return prev[n-1]
```

**Time**: O(m*n), **Space**: O(n) with optimization.

**With obstacles**: When a cell `(i,j)` is an obstacle (blocked), set `dp[i][j] = 0`. The recurrence naturally handles this because zero paths can come through blocked cells.

**Number of paths with obstacles**:
```python
def unique_paths_with_obstacles(grid):
    m, n = len(grid), len(grid[0])
    dp = [[0] * n for _ in range(m)]
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 1:  # obstacle
                dp[i][j] = 0
            elif i == 0 and j == 0:
                dp[i][j] = 1
            elif i == 0:
                dp[i][j] = dp[i][j-1]
            elif j == 0:
                dp[i][j] = dp[i-1][j]
            else:
                dp[i][j] = dp[i-1][j] + dp[i][j-1]
    return dp[m-1][n-1]
```

### Edit Distance (Levenshtein Distance)

**Problem**: Given two strings `word1` and `word2`, convert `word1` to `word2` using operations: insert, delete, replace a character. Each operation costs 1. What is the minimum edit distance?

**Analysis**: This is one of the most important DP problems. Let `dp[i][j]` = minimum cost to convert `word1[0..i-1]` to `word2[0..j-1]`.

Consider the last character of each string:
- If `word1[i-1] == word2[j-1]`: they match, no extra cost. `dp[i][j] = dp[i-1][j-1]`.
- If they differ, we have three choices:
  - Replace: cost 1 + `dp[i-1][j-1]`
  - Delete from word1: cost 1 + `dp[i-1][j]` (skip word1's char)
  - Insert into word1: cost 1 + `dp[i][j-1]` (insert word2's char to match)

So: `dp[i][j] = min(dp[i-1][j-1] + (0 if match else 1), dp[i-1][j] + 1, dp[i][j-1] + 1)`

Base cases:
- `dp[0][j] = j` — converting empty string to word2[0..j-1] requires `j` insertions
- `dp[i][0] = i` — converting word1[0..i-1] to empty string requires `i` deletions

**Implementation**:
```python
def min_distance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i  # delete all chars
    for j in range(n + 1):
        dp[0][j] = j  # insert all chars
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j-1],  # replace
                                   dp[i-1][j],      # delete
                                   dp[i][j-1])      # insert
    return dp[m][n]
```

**Time**: O(m*n), **Space**: O(m*n).

**Space-optimized**: Since `dp[i][j]` only depends on `dp[i-1][j-1]`, `dp[i-1][j]`, `dp[i][j-1]`, you only need two rows:
```python
def min_distance_optimized(word1, word2):
    m, n = len(word1), len(word2)
    prev = [j for j in range(n + 1)]
    for i in range(1, m + 1):
        curr = [i] + [0] * n  # dp[i][0] = i
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                curr[j] = prev[j-1]
            else:
                curr[j] = 1 + min(prev[j-1], prev[j], curr[j-1])
        prev = curr
    return prev[n]
```

**Traceback to find the operations**:
```python
def min_distance_with_ops(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i-1] == word2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j-1], dp[i-1][j], dp[i][j-1])
    # backtrack
    i, j = m, n
    ops = []
    while i > 0 or j > 0:
        if i > 0 and j > 0 and word1[i-1] == word2[j-1]:
            i -= 1; j -= 1  # match, no operation
        elif i > 0 and j > 0 and dp[i][j] == dp[i-1][j-1] + 1:
            ops.append(f"REPLACE {word1[i-1]} with {word2[j-1]}")
            i -= 1; j -= 1
        elif i > 0 and dp[i][j] == dp[i-1][j] + 1:
            ops.append(f"DELETE {word1[i-1]}")
            i -= 1
        else:
            ops.append(f"INSERT {word2[j-1]}")
            j -= 1
    return dp[m][n], list(reversed(ops))
```

## 5. Longest Common Subsequence (LCS)

**Problem**: Given two strings `s1` and `s2`, find the length of the longest subsequence present in both. A subsequence maintains relative order but need not be contiguous.

**Analysis**: Let `dp[i][j]` = LCS length of `s1[0..i-1]` and `s2[0..j-1]`.

Consider the last character of each string:
- If `s1[i-1] == s2[j-1]`: the char can be part of LCS. `dp[i][j] = dp[i-1][j-1] + 1`.
- If they differ: either the char from s1 is not in LCS, or the char from s2 is not. `dp[i][j] = max(dp[i-1][j], dp[i][j-1])`.

**Implementation**:
```python
def longest_common_subsequence(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    return dp[m][n]
```

**Time**: O(m*n), **Space**: O(m*n) — can be optimized to O(min(m,n)) by storing only relevant rows, but the standard table helps for backtracking.

**Reconstructing the LCS string**:
```python
def lcs_string(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    # backtrack
    lcs = []
    i, j = m, n
    while i > 0 and j > 0:
        if s1[i-1] == s2[j-1]:
            lcs.append(s1[i-1])
            i -= 1; j -= 1
        elif dp[i-1][j] > dp[i][j-1]:
            i -= 1
        else:
            j -= 1
    return ''.join(reversed(lcs))
```

**LCS is optimal substructure**: A longest common subsequence of the full strings contains within it a longest common subsequence of prefixes. That's why DP works.

**Applications**:
- Diff tools (like `git diff`) use LCS to find the minimal edit script
- Bioinformatics — DNA sequence alignment
- Plagiarism detection

**Relation to Edit Distance**: LCS of s1 and s2 relates to edit distance. The minimum deletions to make strings equal via only deletions = `len(s1) + len(s2) - 2 * LCS`. That's a useful shortcut when you only need deletions.

## 6. 0/1 Knapsack

**Problem**: Given items with weights `weights` and values `values`, and a bag with capacity `W`. Maximize total value in the bag without exceeding capacity. Each item can be taken at most once.

**Analysis**: Let `dp[i][w]` = maximum value achievable using items `[0..i]` with capacity `w`.

For item `i`:
- If `weights[i] > w`: cannot include it. `dp[i][w] = dp[i-1][w]`.
- If `weights[i] <= w`: can either include or exclude it.
  - Include: `values[i] + dp[i-1][w - weights[i]]`
  - Exclude: `dp[i-1][w]`
  - Take max.

`dp[i][w] = max(dp[i-1][w], values[i] + dp[i-1][w - weights[i]])`

Base case: `dp[0][w] = values[0]` if `weights[0] <= w`, else `0`.

**Implementation**:
```python
def knapsack(weights, values, W):
    n = len(weights)
    dp = [[0] * (W + 1) for _ in range(n)]
    for w in range(W + 1):
        if weights[0] <= w:
            dp[0][w] = values[0]
    for i in range(1, n):
        for w in range(W + 1):
            if weights[i] > w:
                dp[i][w] = dp[i-1][w]
            else:
                dp[i][w] = max(dp[i-1][w], values[i] + dp[i-1][w - weights[i]])
    return dp[n-1][W]
```

**Time**: O(n * W), **Space**: O(n * W).

**Space-optimized (1D)**: Since `dp[i][w]` only reads from `dp[i-1][w]` and `dp[i-1][w - weights[i]]`, we can use a single row processed right-to-left (so we don't overwrite values we still need):
```python
def knapsack_optimized(weights, values, W):
    dp = [0] * (W + 1)
    for i in range(len(weights)):
        for w in range(W, weights[i] - 1, -1):
            dp[w] = max(dp[w], values[i] + dp[w - weights[i]])
    return dp[W]
```

**Why right-to-left**: When processing item `i`, if we go left-to-right, we would use the updated `dp[w - weights[i]]` (which includes item i) instead of the previous row's value. Right-to-left ensures we only read from the previous row's state.

**Backtracking to find which items**:
```python
def knapsack_with_items(weights, values, W):
    n = len(weights)
    dp = [[0] * (W + 1) for _ in range(n)]
    for w in range(W + 1):
        if weights[0] <= w:
            dp[0][w] = values[0]
    for i in range(1, n):
        for w in range(W + 1):
            if weights[i] > w:
                dp[i][w] = dp[i-1][w]
            else:
                dp[i][w] = max(dp[i-1][w], values[i] + dp[i-1][w - weights[i]])
    # backtrack
    w = W
    items = []
    for i in range(n - 1, -1, -1):
        if i == 0:
            if weights[i] <= w and dp[i][w] == values[i]:
                items.append(i)
            break
        if dp[i][w] != dp[i-1][w]:
            items.append(i)
            w -= weights[i]
    return dp[n-1][W], items
```

**Types of knapsack**:
- **0/1**: Each item taken at most once. Use 2D DP or 1D from right to left.
- **Unbounded**: Each item can be taken unlimited times. Process weights left-to-right — because `dp[w - weights[i]]` should include the current item (processed in same iteration).
- **Fractional**: Items can be taken fractionally. Solved with greedy (value/weight ratio sort) — not a DP problem.

## 7. DevOps Angle — Resource Optimization and Deployment Planning

### Container Allocation Problem

**Scenario**: You have a set of microservices with known memory/CPU requirements and you need to schedule them on nodes with limited resources. Each service runs as a container. You want to maximize the number of services placed on available nodes.

This is exactly a 0/1 knapsack where:
- Items = microservices with weights = resource usage (e.g., memory footprint) and values = business priority score or SLA importance
- Capacity = available node resources

```python
def container_allocation(services, node_memory):
    """
    services: list of (memory_mb, priority) tuples
    node_memory: available memory in MB
    Returns: max total priority, selected services
    """
    weights = [s[0] for s in services]
    values = [s[1] for s in services]
    n = len(services)
    dp = [[0] * (node_memory + 1) for _ in range(n)]
    for w in range(node_memory + 1):
        if weights[0] <= w:
            dp[0][w] = values[0]
    for i in range(1, n):
        for mem in range(node_memory + 1):
            if weights[i] > mem:
                dp[i][mem] = dp[i-1][mem]
            else:
                dp[i][mem] = max(dp[i-1][mem], values[i] + dp[i-1][mem - weights[i]])
    return dp[n-1][node_memory]
```

This helps capacity planning — if you're consistently over capacity, you know you need more nodes.

### Deployment Order Problem (DAG of Dependencies)

**Scenario**: Services have dependencies — service A must be running before service B starts. You want to find an ordering to bring up your system after a full outage.

This is a topological sorting problem (covered in stage3 topological sort), but the DP angle is relevant for finding the longest deployment chain to estimate recovery time objective (RTO).

Let `dp[i]` = maximum time to deploy service `i` including all its transitive dependencies. Then:

```
dp[i] = max(dp[dep] + deploy_time[i]) for all deps of i
```

The overall deployment time = max(dp[i]) over all services with no dependencies.

```python
def deployment_time(services, dependencies, deploy_times):
    """
    services: list of service IDs
    dependencies: dict {service: [dependent services]}
    deploy_times: dict {service: time_in_seconds}
    Returns: maximum deployment chain time
    """
    # Build reverse graph: service -> list of services that depend on it
    graph = {s: [] for s in services}
    in_degree = {s: 0 for s in services}
    for svc, deps in dependencies.items():
        for dep in deps:
            graph[dep].append(svc)
            in_degree[svc] += 1

    dp = {s: deploy_times[s] for s in services}
    queue = [s for s in services if in_degree[s] == 0]
    while queue:
        curr = queue.pop(0)
        for nxt in graph[curr]:
            # nxt depends on curr, so curr's deploy time contributes to nxt
            dp[nxt] = max(dp[nxt], dp[curr] + deploy_times[nxt])
            in_degree[nxt] -= 1
            if in_degree[nxt] == 0:
                queue.append(nxt)
    return max(dp.values())
```

This tells you the minimum time to get all services running, which informs your RTO SLA.

### Canary Deployment Analysis

**Scenario**: You have a set of feature flags and their expected revenue impact vs rollback cost. You can only ship a limited number of canary deployments per sprint. Which features maximize expected value?

This is a variant of the 0/1 knapsack:
- Items = feature flags
- Weight = engineering effort / risk score
- Value = expected revenue lift

```python
def canary_selection(features, max_risk_budget):
    """
    features: list of (risk_score, expected_revenue_lift)
    max_risk_budget: total risk budget per sprint
    """
    # risk_score as weight, revenue_lift as value
    # Select features to maximize expected revenue within risk budget
    pass  # same pattern as knapsack
```

### Rolling Update Strategy (Minimize Service Disruption)

**Scenario**: You're rolling out a new version of an application across instances. The update policy: stop one instance, deploy, start, then move to next. Each instance being updated is briefly unavailable. Given a list of instances with different SLA requirements, in what order should you update them to minimize business impact?

This is a scheduling problem related to weighted job sequencing:
- Jobs = instances (with "profit" = SLA weight, "duration" = update time)
- Goal: maximize weighted throughput (served requests during update window)

This has a DP solution (knapsack-style) when problem size is bounded, but for large-scale production, greedy heuristics often apply (update low-traffic instances first).

### Database Migration Planning

**Scenario**: You need to migrate a database schema. The migration has multiple steps with dependencies (e.g., add new column as nullable, backfill data, add NOT NULL constraint). Each step has a duration and blocking risk. You have a maintenance window of duration `W`. How many migration steps can you fit?

This is exactly the unbounded knapsack: `dp[w] = max(dp[w], value[w-step_duration] + 1)`, where you maximize the number of steps completed within window `W`. Each step can be done at most once (the order matters but the count of completable steps is what's being optimized).

### Incident Response Time Optimization

**Scenario**: During a production incident, you have multiple investigation tasks to complete. Each task has an estimated time and an impact on resolution (how much it reduces the time to restore service). Given a fixed incident response window, which tasks should you prioritize?

This is a 0/1 knapsack where:
- Items = investigation tasks
- Weight = time consumed by the task
- Value = impact on resolution time (e.g., MTTR reduction)

```python
def incident_response_planning(tasks, available_time):
    """
    tasks: list of (duration_minutes, mttr_reduction_minutes)
    available_time: total time before escalation threshold
    Returns: max total mttr reduction, selected tasks
    """
    n = len(tasks)
    dp = [[0] * (available_time + 1) for _ in range(n)]
    
    for w in range(available_time + 1):
        if tasks[0][0] <= w:
            dp[0][w] = tasks[0][1]
    
    for i in range(1, n):
        dur, impact = tasks[i]
        for w in range(available_time + 1):
            if dur > w:
                dp[i][w] = dp[i-1][w]
            else:
                dp[i][w] = max(dp[i-1][w], impact + dp[i-1][w - dur])
    
    return dp[n-1][available_time]
```

This type of analysis is useful for runbooks — prioritizing which checks to run first when time is limited.

### Multi-Region Failover Planning

**Scenario**: You have regions with different latencies and failure probabilities. During a region failure, you need to route traffic to backup regions. Each region can handle a certain additional load (capacity). The goal is to maximize the total capacity covered during failover.

This is a variant of the knapsack where:
- Items = backup regions
- Weight = latency penalty (increased latency from routing to that region)
- Value = additional capacity provided

```python
def failover_planning(regions, max_latency_penalty):
    """
    regions: list of (additional_capacity_rps, latency_penalty_ms)
    max_latency_penalty: budget for increased latency
    """
    # Sort by capacity/latency ratio
    sorted_regions = sorted(regions, 
                           key=lambda r: r[0] / r[1], 
                           reverse=True)
    capacity = 0
    penalty = 0
    selected = []
    for cap, pen in sorted_regions:
        if penalty + pen <= max_latency_penalty:
            selected.append((cap, pen))
            capacity += cap
            penalty += pen
    return capacity, selected
```

**Critical insight**: The DP approach is needed when the interactions between choices are complex — when selecting one region affects the useful capacity of another (e.g., they share a common network path). Simple greedy breaks down there.

### Configuration Drift Detection

**Scenario**: You have expected configuration files (e.g., Kubernetes manifests, Terraform files) and actual deployed configurations. You want to detect drift — unintended changes. How do you quantify the difference?

This is a variant of the Longest Common Subsequence (LCS) problem. The lines that differ between expected and actual are those NOT in the LCS. The "distance" between files = total lines - LCS length.

```python
def config_drift_score(expected_lines, actual_lines):
    """
    Returns: drift percentage (higher = more drift)
    """
    m, n = len(expected_lines), len(actual_lines)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if expected_lines[i-1] == actual_lines[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    lcs_length = dp[m][n]
    # Drift score: how many lines differ
    return 1.0 - (2 * lcs_length) / (m + n)
```

**For YAML specifically**: You can normalize the YAML (parse, sort keys deterministically), then compute LCS on the normalized representation. This catches structural drift even when ordering differs.

### Release Canditate Selection

**Scenario**: You have a set of commits with "risk scores" (change size, files touched, test coverage) and "business value" scores. You can only include commits in the release that collectively stay under a risk budget. Which commits maximize business value delivered?

```python
def release_candidate_selection(commits, risk_budget):
    """
    commits: list of (commit_id, risk_score, business_value)
    risk_budget: maximum cumulative risk allowed
    """
    weights = [c[1] for c in commits]
    values = [c[2] for c in commits]
    n = len(commits)
    dp = [[0] * (risk_budget + 1) for _ in range(n)]
    for w in range(risk_budget + 1):
        if weights[0] <= w:
            dp[0][w] = values[0]
    for i in range(1, n):
        for w in range(risk_budget + 1):
            if weights[i] > w:
                dp[i][w] = dp[i-1][w]
            else:
                dp[i][w] = max(dp[i-1][w], values[i] + dp[i-1][w - weights[i]])
    return dp[n-1][risk_budget]
```

This helps release managers make data-driven decisions about what goes in a release.

### Capacity Planning for Seasonal Traffic

**Scenario**: You need to scale infrastructure for expected traffic spikes. Different infrastructure configurations have different costs and capacities. You have a budget for additional capacity. How do you allocate?

This is a bounded knapsack (each infrastructure type has limited instances available).

```python
def capacity_planning(configurations, budget):
    """
    configurations: list of (cost_per_unit, capacity_rps, available_units)
    budget: total spend for capacity increase
    """
    # Bounded knapsack with multiple copies of each item
    dp = [0] * (budget + 1)
    for cost, capacity, units in configurations:
        for u in range(units):
            for w in range(budget, cost - 1, -1):
                dp[w] = max(dp[w], dp[w - cost] + capacity)
    return max(dp)
```

### Summary Table

| DP Pattern | DevOps Use Case |
|------------|-----------------|
| 0/1 Knapsack | Container allocation, feature selection |
| Unbounded Knapsack | Database migration step planning |
| LCS | Configuration drift detection, YAML diff |
| Edit Distance | Infrastructure-as-code change validation |
| Linear DP (Fibonacci-style) | Incident response time prediction |
| 2D DP (Grid) | Multi-region failover path planning |

### Key Takeaways for DevOps Engineers

1. **Capacity planning** often reduces to knapsack — maximize resource utilization given constraints.
2. **Deployment chains** can be modeled as DAGs with DP computing longest paths (critical chain).
3. **Rollback optimization** uses DP to decide which services to prioritize during incident recovery.
4. **Configuration validation** uses edit distance / LCS to detect unexpected changes in infrastructure-as-code.

DP is not just an interview topic — it's a mental framework for optimization under constraints, which is exactly what platform engineering, SRE, and DevOps roles do daily.