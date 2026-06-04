# Greedy Algorithms

## 1. The Core Idea: Local Optimum Leads to Global Optimum

A greedy algorithm makes the locally optimal choice at each step, with the hope that these local choices lead to a globally optimal solution. Unlike dynamic programming, which explores all subproblem possibilities, greedy commits to one choice early and never revisits it.

The critical question for any greedy problem: **does making the locally optimal choice ever prevent us from achieving the globally optimal solution?** When the answer is no — because the problem has the greedy-choice property and optimal substructure — greedy is correct and dramatically faster than DP.

**Greedy-choice property**: A globally optimal solution can be built by making a locally optimal (greedy) choice. This must be proven for each problem.

**Optimal substructure**: An optimal solution to the problem contains within it optimal solutions to subproblems. This is the same property required for DP, but combined with greedy-choice, it means we can just keep making greedy choices.

**Key difference from DP**: DP explores all possibilities and picks the best among subproblem solutions. Greedy makes the best choice immediately and only solves one subproblem. This makes greedy O(n) or O(n log n) instead of O(n²) or worse.

**When greedy works**:
- Two or more parts of the solution compete for a shared resource, and the locally fair choice leads to global fairness.
- The problem has a matroid structure (weighted matroid scheduling, Kruskal's MST).

**When greedy fails**: When the interaction between choices is complex and a bad early choice can doom later options. Example: scheduling with overlapping time windows where the locally "earliest start" choice might block many later tasks.

## 2. Activity Selection

**Problem**: Given `n` activities with start and finish times, select the maximum number of activities that can be performed by a single person, assuming a person can only work on one activity at a time.

**Greedy insight**: Sort activities by their finish time (earliest finishing first), then repeatedly select the next activity that starts after the last selected activity finishes. This maximizes the number of activities because picking the one that finishes earliest leaves maximum room for subsequent activities.

**Why this is optimal**: Any optimal solution can be transformed into the greedy solution without reducing the number of selected activities. The earliest-finishing activity leaves the most time for others.

```python
def activity_selection(activities):
    """
    activities: list of (start, finish) tuples
    Returns: maximum set of non-overlapping activities
    """
    # Sort by finish time
    sorted_activities = sorted(activities, key=lambda x: x[1])
    result = [sorted_activities[0]]
    last_finish = sorted_activities[0][1]
    for start, finish in sorted_activities[1:]:
        if start >= last_finish:
            result.append((start, finish))
            last_finish = finish
    return result
```

**Proof sketch**: Let `S` be the optimal solution and let `a1` be the activity in `S` with the earliest finish time. If `a1` is also the first activity selected by greedy, we're done. If not, replace `S`'s first activity with `a1` — `a1` finishes no later, so the replacement doesn't reduce the number of activities that fit in the remainder. Induction proceeds for the remainder.

**Weighted Activity Selection (Job Sequencing with Deadlines)**:
When each activity has a profit and a deadline, schedule activities to maximize total profit. Each activity takes one time unit. Greedy: sort by profit descending, for each activity find the latest available slot before its deadline.

```python
def weighted_activity_selection(jobs):
    """
    jobs: list of (deadline, profit) tuples
    Returns: maximum profit scheduling
    """
    # Sort by profit descending
    sorted_jobs = sorted(jobs, key=lambda x: x[1], reverse=True)
    slots = [False] * max(job[0] for job in jobs)
    total_profit = 0
    for deadline, profit in sorted_jobs:
        # Find latest available slot
        for t in range(deadline - 1, -1, -1):
            if not slots[t]:
                slots[t] = True
                total_profit += profit
                break
    return total_profit
```

**Time**: O(n log n) for sorting, O(n²) for slot finding if done naively. With union-find (disjoint set), O(n α(n)).

## 3. Jump Game

**Problem**: Given an array `nums` where `nums[i]` is the maximum jump length from position `i`, determine if you can reach the last index from the start.

**Analysis**: At each position, you can jump up to `nums[i]` steps forward. The question is whether there's a path through the array.

**Greedy approach**: Keep track of the farthest reachable index seen so far. Iterate through the array; if at any point the current index is beyond the farthest reachable, you can't proceed. Otherwise, update the farthest reachable with `max(farthest, i + nums[i])`. If `farthest >= last index`, return True.

```python
def can_jump(nums):
    farthest = 0
    for i, jump in enumerate(nums):
        if i > farthest:
            return False  # can't reach this position
        farthest = max(farthest, i + jump)
        if farthest >= len(nums) - 1:
            return True
    return True
```

**Time**: O(n), **Space**: O(1).

**Why greedy works**: The only thing that matters is whether you can reach the end, not *which* path you take. If you can reach a position, the exact sequence of jumps that got you there doesn't matter for determining future reachability.

**Minimum Jumps to End** (variant):

```python
def min_jump(nums):
    if len(nums) <= 1:
        return 0
    jumps = 0
    current_end = 0
    farthest = 0
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        if i == current_end:
            jumps += 1
            current_end = farthest
            if current_end >= len(nums) - 1:
                return jumps
    return jumps
```

This is greedy: when you reach the end of the current "jump range," you must make a jump. Each jump extends the range as far as possible.

## 4. Gas Station

**Problem**: Given gas stations with `gas[i]` amount of gas and a cost `cost[i]` to travel from station `i` to `i+1` (circular), determine the starting station index from which you can complete the circuit. If no such station exists, return -1.

**Greedy insight**: If total gas across all stations >= total cost, a solution exists. The key observation: if starting from station `i` you cannot reach station `j` (gas shortage), then **no** station between `i` and `j` can be the starting point. Why? Because if `i` can't make it to `j`, adding more gas at any intermediate station `k` (where `i < k < j`) would only help if station `k` had surplus — but the trip from `i` to `k` already consumed that surplus. So skip all stations in `[i, j]` and try `j+1` as the new start.

**Algorithm**:
```python
def gas_station(gas, cost):
    total_tank = 0
    curr_tank = 0
    start = 0
    for i in range(len(gas)):
        total_tank += gas[i] - cost[i]
        curr_tank += gas[i] - cost[i]
        if curr_tank < 0:
            start = i + 1
            curr_tank = 0
    return start if total_tank >= 0 else -1
```

**Time**: O(n), **Space**: O(1).

**Proof of correctness**:
- Let `total = sum(gas) - sum(cost)`. If `total < 0`, no solution exists.
- If `total >= 0`, exactly one solution exists (if array has no duplicate equivalent results).
- When `curr_tank < 0` at station `i`, the journey from `start` to `i` is impossible. Any station `k` in `[start, i]` has less cumulative gas than the path requires to reach `i`. Since `total >= 0`, the deficit will be compensated by surplus later, but `k` can't generate enough to reach `i`. So `start` is discarded.

**Why one pass works**: When the path fails at `i`, we know `start` is invalid, so we try `start = i+1`. We never revisit earlier stations because we've proven none of them can work. This is O(n).

## 5. Task Scheduling

### Non-Preemptive Task Scheduling (Single Machine)

**Problem**: Given tasks with processing times and deadlines, schedule them to maximize the number of tasks completed before their deadline. Each task takes 1 unit of time.

**Greedy**: Sort by deadline ascending. For each task, if there's a free slot before its deadline, schedule it. Track which time slots are occupied.

```python
def task_scheduling(tasks):
    """
    tasks: list of (deadline, profit) tuples
    Returns: maximum tasks completed, scheduled tasks
    """
    # Sort by deadline
    sorted_tasks = sorted(tasks, key=lambda x: x[0])
    schedule = [-1] * max(t[0] for t in tasks)
    total_profit = 0
    for deadline, profit in sorted_tasks:
        # Find a free slot before deadline
        for t in range(deadline - 1, -1, -1):
            if schedule[t] == -1:
                schedule[t] = profit
                total_profit += profit
                break
    return total_profit, [i for i, v in enumerate(schedule) if v != -1]
```

**Time**: O(n * max_deadline). Can be optimized to O(n log n) with union-find (disjoint set) to find the latest free slot in near-constant time.

### Preemptive Scheduling (Earliest Deadline First)

When tasks can be preempted, EDF is optimal for minimizing maximum lateness. At any time, run the task with earliest deadline. This is trivially greedy because preemption handles the "hardness" of fitting tasks.

**Maximum lateness**: `L_max = max(f_i - d_i)` over all tasks, where `f_i` is the finish time and `d_i` is the deadline. EDF minimizes this.

```python
def edf_schedule(tasks):
    """
    tasks: list of (processing_time, deadline)
    Returns: schedule order, max lateness
    """
    # Sort by deadline
    sorted_tasks = sorted(tasks, key=lambda x: x[1])
    time = 0
    max_lateness = 0
    for pt, deadline in sorted_tasks:
        time += pt
        max_lateness = max(max_lateness, time - deadline)
    return max_lateness
```

### Minimizing Sum of Completion Times (SPT Rule)

**Problem**: Minimize the sum of completion times (average completion time) for a set of jobs on a single machine. Schedule is shortest processing time first.

**Greedy**: Sort by processing time ascending. The proof: swapping any out-of-order pair (longer job before shorter job) reduces total completion time.

```python
def sum_completion_times(jobs):
    """
    jobs: list of processing times
    Returns: minimum sum of completion times
    """
    sorted_jobs = sorted(jobs)
    time = 0
    total = 0
    for job in sorted_jobs:
        time += job
        total += time
    return total
```

This is provably optimal — the sum of completion times is minimized by SPT. The insight is that each job's completion time is the sum of all jobs scheduled before it plus itself. Putting shorter jobs first reduces the waiting time for all subsequent jobs.

## 6. DevOps Angle — Job Scheduling and Load Balancing

### Job Queue Scheduling in CI/CD Systems

**Scenario**: You have a queue of build jobs waiting to be assigned to runners (agents). Each job has a priority (based on PR age, critical path, etc.) and an estimated duration. Runners are homogeneous. How do you schedule to maximize throughput?

**Greedy rule**: Highest priority first (HPF) is the natural choice. However, if jobs have very different durations, HPF can cause a "priority inversion" where a short high-priority job waits behind a long low-priority job. The **Shortest Job First (SJF)** variant minimizes average wait time but may starve high-priority jobs.

A practical middle ground in CI systems: priority queues with aging — boost priority of waiting jobs over time so no job starves indefinitely.

```python
import heapq
from dataclasses import dataclass
from typing import List

@dataclass
class BuildJob:
    job_id: str
    priority: int  # higher = more urgent
    estimated_duration: int
    wait_time: int = 0

def schedule_builds(jobs: List[BuildJob], available_runners: int) -> List[str]:
    """
    Schedule jobs to runners using priority-based greedy.
    Higher priority jobs scheduled first.
    """
    # Age jobs: increment wait_time, recalculate effective priority
    for job in jobs:
        job.wait_time += 1  # time passes
    
    # Sort by effective priority (priority + aging factor)
    def effective_priority(j):
        return j.priority + j.wait_time * 0.1  # aging weight
    
    sorted_jobs = sorted(jobs, key=effective_priority, reverse=True)
    
    # Assign to runners (simulate)
    schedule = []
    for job in sorted_jobs[:available_runners]:
        schedule.append(f"{job.job_id} on runner")
    return schedule
```

### Load Balancing Across Servers

**Problem**: You have `n` jobs arriving with known resource requirements and `m` servers with capacity limits. You need to assign jobs to minimize the maximum load on any server (makespan minimization). This is the "load balancing" or "scheduling on identical machines" problem.

**Greedy heuristics**:

1. **List scheduling (LPT - Longest Processing Time first)**: Sort jobs by size descending, assign each to the least loaded server so far. Approximation ratio: 4/3 for LPT, 2 for arbitrary order.
2. **Round-robin**: Distribute jobs in circular fashion. Simple but not adaptive to actual load.
3. **Best-fit decreasing**: Sort jobs descending, place each in the server with the smallest load that can accommodate it.

```python
def load_balance_servers(jobs, num_servers):
    """
    jobs: list of resource requirements
    num_servers: number of available servers
    Returns: assignment dict, max load
    """
    servers = [0] * num_servers  # current load of each server
    assignment = {i: [] for i in range(num_servers)}
    
    for job in sorted(jobs, reverse=True):
        # Find server with minimum load
        min_server = 0
        min_load = servers[0]
        for i in range(1, num_servers):
            if servers[i] < min_load:
                min_load = servers[i]
                min_server = i
        servers[min_server] += job
        assignment[min_server].append(job)
    
    return assignment, max(servers)
```

**Complexity**: O(n * m) with naive server search. Can be optimized to O(n log m) with a min-heap for server loads.

**Why greedy works here**: For identical machines, LPT gives a 4/3 approximation of optimal — close enough for practical scheduling where exact optimal is NP-hard.

### Kubernetes Pod Scheduling

In Kubernetes, the scheduler uses predicates (hard constraints) and priorities (soft preferences) to place pods. The priority functions are greedy:
- **LeastRequestedPriority**: prefer nodes with fewer allocated resources
- **MostRequestedPriority**: the opposite (for bin-packing)
- **ImageLocalityPriority**: prefer nodes that already have the container image

```python
def simple_k8s_schedule(pods, nodes):
    """
    Simple greedy scheduler:
    1. Filter nodes by resources (predicates)
    2. Score remaining nodes by priority functions (greedy selection)
    """
    schedule = {}
    for pod in pods:
        feasible_nodes = [
            n for n in nodes
            if n.cpu >= pod.cpu_request and n.memory >= pod.memory_request
        ]
        if not feasible_nodes:
            raise Exception(f"No node can fit pod {pod}")
        # Greedy: pick node with most available resources after placement
        best_node = min(feasible_nodes, 
                        key=lambda n: n.cpu - pod.cpu_request + n.memory - pod.memory_request)
        best_node.cpu -= pod.cpu_request
        best_node.memory -= pod.memory_request
        schedule[pod.name] = best_node.name
    return schedule
```

### Blue-Green Deployment Decision

**Scenario**: You have two environments (blue = current production, green = new version). You want to switch traffic from blue to green without service interruption. Traffic shift is incremental (e.g., 5% -> 10% -> 50% -> 100%). Each shift has a risk (some users see the new version early). How do you decide when to accelerate vs. slow down the shift?

**Greedy approach**: At each decision point, if error rate and latency are within acceptable thresholds, shift more traffic. The "threshold-based greedy" is essentially a hill-climbing approach to find the maximum safe traffic percentage.

```python
def blue_green_decision(current_traffic_ratio, health_metrics, thresholds):
    """
    Greedy: if metrics are good, increase green traffic
    current_traffic_ratio: current % of traffic to green (0.0 to 1.0)
    health_metrics: {'error_rate': float, 'p99_latency_ms': float}
    thresholds: {'max_error_rate': float, 'max_p99_latency': float}
    """
    if (health_metrics['error_rate'] <= thresholds['max_error_rate'] and
        health_metrics['p99_latency_ms'] <= thresholds['max_p99_latency']):
        # Accelerate: increase green traffic by 10%
        return min(1.0, current_traffic_ratio + 0.1)
    else:
        # Revert or slow down: reduce green traffic
        return max(0.0, current_traffic_ratio - 0.05)
```

This is greedy because each decision is based on current metrics only — it doesn't plan multiple steps ahead. If metrics degrade rapidly, you might oscillate, which is why real systems use hysteresis and cooldown periods.

### Database Connection Pool Sizing

**Scenario**: You have a pool of database connections with a maximum size. Multiple application instances compete for these connections. Under load, which queries should get connections first?

**Greedy rule**: Higher-priority transactions (e.g., user-facing API requests) get connections before lower-priority ones (e.g., batch jobs, analytics). Within the same priority class, use shortest expected duration first.

This is a priority queue with SJF within priority bands — essentially the multi-level queue scheduling used in operating systems.

### Summary Table

| Greedy Problem | DevOps Scenario |
|----------------|-----------------|
| Activity Selection (max non-overlapping) | Run limited CI agents optimally |
| Jump Game | Network packet routing, capacity reachability |
| Gas Station | Multi-region failover, fuel planning |
| Task Scheduling (deadline) | Cron job scheduling, maintenance windows |
| LPT Load Balancing | Build queue across runners |
| EDF (preemptive) | Latency-sensitive request handling |
| SJF | Batch job ordering for fast throughput |

### When Greedy Fails in DevOps

Not every optimization is greedy-solvable. Watch out for:

1. **Global dependencies**: If a deployment decision affects multiple future decisions in non-linear ways, a local choice might lead to a bad global outcome.
2. **Stateful systems**: Load balancing that doesn't consider session affinity or data locality can cause cache misses that hurt performance far more than the saved computation from simple greedy.
3. **Multi-resource constraints**: Greedy works well for single-resource knapsack, but real infrastructure has CPU, memory, network, and storage constraints simultaneously. This is multi-dimensional bin packing, NP-hard, and greedy heuristics can be far from optimal.

In practice, production systems often combine greedy heuristics with local search (simulated annealing, genetic algorithms) for these harder problems. The greedy gives a fast baseline; the local search improves it.

### Key Takeaways

- **Greedy is O(n) or O(n log n)** — much faster than DP's exponential possibilities.
- The hard part is **proving** the greedy-choice property. Once proven, implementation is usually straightforward.
- In DevOps, greedy underlies most scheduling, allocation, and routing decisions because speed matters more than perfection in real-time systems.
- **Match the problem structure to the greedy rule**: earliest finish for activity selection, shortest duration for completion time minimization, least load for load balancing.

## Appendix: Proof Templates for Greedy Correctness

When solving greedy problems, you need to justify why the greedy choice is safe. Here are common proof patterns:

### Exchange Argument

Used for: Scheduling problems (activity selection, task sequencing).

**Pattern**: Show that any optimal solution can be transformed into the greedy solution without reducing its value, by repeatedly swapping out-of-order elements.

**Example for activity selection**:
- Let `O` be an optimal solution, sorted by finish time. Let `g1` be the greedy's first activity (earliest finish).
- If `O`'s first activity is `g1`, we're aligned.
- If not, `O`'s first activity finishes no earlier than `g1` (because `g1` has the earliest finish among all activities). Replace `O`'s first activity with `g1`. The replacement doesn't reduce the number of activities that fit in the remaining time.
- Continue inductively for subsequent positions.

### Greedy Stays Ahead

Used for: Problems like fractional knapsack, Huffman coding.

**Pattern**: At each step, show the greedy solution is at least as good as any other solution after the same number of choices.

**Example for fractional knapsack**: After selecting items by value/weight ratio, greedy has maximal value density for the weight consumed so far. Since all remaining items have equal or lower ratio, no alternative can beat the greedy total.

### MATROID Structure

Some optimization problems have a matroid structure — a generalization of linear independence. Problems that are matroids admit greedy algorithms that are both correct and optimal.

**Definition**: A matroid is a set system (E, I) where:
1. Hereditary: If A ⊆ B and B ∈ I, then A ∈ I (subsets of independent sets are independent)
2. Exchange: If A, B ∈ I and |A| > |B|, then ∃e ∈ A \ B such that B ∪ {e} ∈ I

**Examples of matroids**:
- Linear matroid: E = vectors, I = linearly independent sets. Greedy finds max weight independent set.
- Graphic matroid: E = edges, I = forests (acyclic edge sets). Greedy via Kruskal finds minimum spanning tree.

**Implication**: If your problem's constraints form a matroid, greedy works. This explains why MST (Kruskal/Prim) is greedy-solvable.

### Critical Thinking Questions

Before committing to greedy, ask:
1. Does making the locally optimal choice constrain future options irreversibly?
2. Is there a counterexample where local optimum leads to global optimum failure?
3. Can I construct a scenario where a non-greedy choice in step 2 would have enabled better choices in step 3?

**Example of greedy failure**: Scheduling with both deadlines AND profits where tasks have varying lengths and deadlines overlap in complex ways. The globally optimal solution may require skipping a high-profit task to fit multiple medium-profit tasks that together exceed the single task's value.

**Test your intuition**: Always try to construct a counterexample before implementing greedy. If you can't find one and the structure suggests greedy, the algorithm is likely correct.

## Problem-Solving Checklist for Greedy

1. **Sort** the data by some key (finish time, start time, profit, weight, etc.)
2. **Select** items one by one based on the greedy criterion
3. **Validate** the selection doesn't conflict with already-selected items
4. **Prove** (informally or formally) that the greedy choice is safe
5. **Handle edge cases**: empty input, single item, all items conflict

For implementation, verify:
- O(n log n) sorting dominates
- O(n) selection scan after sorting
- Edge cases: what if all items conflict? What if one item fits everything?

## Extended DevOps Scenarios

### Network Bandwidth Allocation

**Scenario**: You have a network link with limited bandwidth and multiple traffic flows with different priority levels and bandwidth requirements. You need to decide how to allocate bandwidth to maximize business value during congestion.

**Greedy approach**: Sort flows by priority/bandwidth ratio (value per unit), allocate bandwidth in descending order until the link is saturated.

```python
def bandwidth_allocation(flows, link_capacity):
    """
    flows: list of {'id': str, 'priority': int, 'bw_needed': int}
    link_capacity: total bandwidth
    Returns: allocation dict, unallocated bandwidth
    """
    # Sort by value (priority / bandwidth)
    sorted_flows = sorted(flows, 
                          key=lambda f: f['priority'] / f['bw_needed'], 
                          reverse=True)
    allocated = {}
    used = 0
    for flow in sorted_flows:
        if used + flow['bw_needed'] <= link_capacity:
            allocated[flow['id']] = flow['bw_needed']
            used += flow['bw_needed']
        else:
            # Partial allocation: give proportionally from remaining
            remaining = link_capacity - used
            if remaining > 0:
                allocated[flow['id']] = remaining
                used = link_capacity
            break
    return allocated, link_capacity - used
```

This is similar to fractional knapsack — we're allocating bandwidth proportionally when we can't fully satisfy a flow.

### Cache Eviction (Least Recently Used)

**Scenario**: You have a cache with fixed size. Multiple requests come for different resources. Which should you evict when the cache is full?

**Greedy (LRU)**: When cache is full and a new item arrives, evict the least recently used item. This isn't globally optimal for all access patterns, but works well for temporal locality — which is the common case.

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = OrderedDict()
    
    def access(self, key):
        if key in self.cache:
            self.cache.move_to_end(key)  # mark as recently used
            return self.cache[key]
        return None
    
    def insert(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
            self.cache[key] = value
        else:
            if len(self.cache) >= self.capacity:
                self.cache.popitem(last=False)  # evict LRU
            self.cache[key] = value
```

**Why greedy works for LRU**: The assumption is that recently accessed items are more likely to be accessed again. Making the locally optimal choice (evict LRU) is justified by temporal patterns in real workloads. If access patterns are adversarial, LRU can perform poorly, but for typical web serving, databases, and CDN workloads, it's effective.

### Kubernetes Resource Quota Management

**Scenario**: Multiple teams request resource quotas (CPU, memory). The cluster has fixed capacity. How do you allocate to maximize overall utility?

**Greedy approach**: Sort requests by priority/requested_ratio, allocate in order until capacity exhausted.

```python
def quota_allocation(requests, cluster_cpu, cluster_memory):
    """
    requests: list of {'team': str, 'cpu': int, 'memory': int, 'priority': int}
    Returns: allocation dict, remaining capacity
    """
    # Sort by priority density (how important per unit resource)
    sorted_requests = sorted(requests, 
                             key=lambda r: r['priority'] / (r['cpu'] + r['memory']),
                             reverse=True)
    cpu_used = 0
    memory_used = 0
    allocations = {}
    for req in sorted_requests:
        # Check if we can satisfy the full request
        if (cpu_used + req['cpu'] <= cluster_cpu and
            memory_used + req['memory'] <= cluster_memory):
            allocations[req['team']] = {'cpu': req['cpu'], 'memory': req['memory']}
            cpu_used += req['cpu']
            memory_used += req['memory']
        else:
            # Partial allocation or skip
            remaining_cpu = cluster_cpu - cpu_used
            remaining_mem = cluster_memory - memory_used
            if remaining_cpu > 0 and remaining_mem > 0:
                # Proportional allocation
                cpu_fraction = remaining_cpu / req['cpu']
                mem_fraction = remaining_mem / req['memory']
                fraction = min(cpu_fraction, mem_fraction)
                allocations[req['team']] = {
                    'cpu': int(req['cpu'] * fraction),
                    'memory': int(req['memory'] * fraction)
                }
    return allocations, {
        'cpu': cluster_cpu - cpu_used,
        'memory': cluster_memory - memory_used
    }
```

**Limitation**: Multi-dimensional knapsack (CPU and memory simultaneously) isn't truly solved by greedy. This gives an approximation useful for initial allocation, but real systems use more sophisticated bin-packing algorithms.

### Log Rotation Decision

**Scenario**: You have limited disk space for logs. Multiple services produce logs at different rates with different retention values. Which logs should you keep/delete when approaching disk limit?

**Greedy**: Delete logs with lowest value-to-size ratio first (lowest business importance per MB).

```python
def log_rotation_decision(logs, max_disk_mb):
    """
    logs: list of {'service': str, 'size_mb': int, 'retention_value': int}
    max_disk_mb: maximum allowed disk usage
    Returns: logs to delete, remaining disk usage
    """
    current_usage = sum(log['size_mb'] for log in logs)
    if current_usage <= max_disk_mb:
        return [], current_usage
    
    # Sort by value density (retention value per MB, lowest first for deletion)
    logs_by_value = sorted(logs, 
                            key=lambda l: l['retention_value'] / l['size_mb'])
    
    to_delete = []
    freed = 0
    for log in logs_by_value:
        if current_usage - freed - log['size_mb'] < max_disk_mb:
            break
        to_delete.append(log)
        freed += log['size_mb']
    
    return to_delete, current_usage - freed
```

**Note**: This deletes the lowest-value logs first, which is locally optimal but may not be globally optimal if there are dependencies (log A is needed to debug log B). Real log rotation systems often use more complex rules.