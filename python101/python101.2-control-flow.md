# Python 101.2 — Control Flow

**Module:** Python 101.2  
**Goal:** Master if/elif/else, for loops (including enumerate/zip/range/dict.items), while loops, the match statement (Python 3.10+), break/continue/pass, and ternary expressions.  
**DSA relevance:** Iteration is the foundation of array traversal, tree traversal, and graph traversal — everything builds from here.  
**DevOps relevance:** Processing log lines, filtering AWS resource lists, idempotent state-based logic for infrastructure automation.

---

## 1. if / elif / else

Python's conditional syntax is clean and indentation-driven. No parentheses required, no braces, no `switch` keyword — just `if`, `elif`, and `else`.

```python
status = "running"

if status == "running":
    print("Service is up")
elif status == "stopped":
    print("Service is down")
elif status == "restarting":
    print("Service is cycling")
else:
    print("Unknown status")
```

### Idempotent conditional logic (DevOps angle)

In configuration management, you often want to act only when the current state differs from the desired state. This is idempotent logic — running the script multiple times produces the same result.

```python
desired_state = "running"
current_state = "stopped"  # fetched from API, config file, etc.

if current_state != desired_state:
    # Only acts if states differ — idempotent
    print(f"Transitioning from {current_state} to {desired_state}")
else:
    print("No action needed — already in desired state")
```

### Chained comparisons

Python allows natural chained comparisons:

```python
# This is NOT valid in most languages — Python makes it clean
if 0 <= attempt_count <= 3:
    print(f"Attempt {attempt_count} of 3")
```

### Truthiness

Python has a philosophy of "explicit is better than implicit," but it also follows the principle that everything has a truth value. Know what evaluates to `False`:

```python
bool(False)        # False
bool(None)         # False
bool(0)            # False
bool(0.0)          # False
bool([])           # False — empty list
bool({})           # False — empty dict
bool(())           # False — empty tuple
bool("")           # False — empty string
bool(set())        # False — empty set

# Everything else is True
bool("pending")    # True
bool([1, 2])       # True
bool(-1)           # True
```

Use this to your advantage:

```python
# Instead of: if len(errors) > 0
# Write:       if errors:   (Pythonic and cleaner)

results = []  # simulate empty results
if results:
    print(f"Processing {len(results)} items")
else:
    print("No results to process")
```

---

## 2. for Loops

The `for` loop in Python iterates over any **iterable** — a sequence, a file, a generator, anything that implements the iterator protocol. This is foundational to DSA: arrays, linked lists, trees, and graphs are all about "visit every element."

### Basic iteration

```python
# Iterate over any iterable
regions = ["us-east-1", "us-west-2", "eu-west-1"]
for region in regions:
    print(f"Region: {region}")
```

### Using enumerate — when you need the index

`enumerate` wraps an iterable and returns `(index, value)` pairs. Essential when you need both position and value:

```python
log_lines = [
    "Jun  4 10:15:23 web-01 nginx: 200 GET /api/users",
    "Jun  4 10:15:24 web-01 nginx: 500 GET /api/orders",
    "Jun  4 10:15:25 web-02 nginx: 200 GET /api/health",
]

for line_num, line in enumerate(log_lines, start=1):
    print(f"[{line_num:03d}] {line}")
```

Output:
```
[001] Jun  4 10:15:23 web-01 nginx: 200 GET /api/users
[002] Jun  4 10:15:24 web-01 nginx: 500 GET /api/orders
[003] Jun  4 10:15:25 web-02 nginx: 200 GET /api/health
```

> **DSA note:** Numbered line iteration is analogous to indexed array access. `line_num` is your index, `line` is your value at that index. When you see `for i in range(len(arr))`, you're doing the same thing, just manually.

### Using zip — parallel iteration

When you have multiple lists and want to iterate over them simultaneously:

```python
instance_ids = ["i-0abc123", "i-0def456", "i-0ghi789"]
instance_names = ["web-01", "web-02", "db-01"]
instance_zones = ["us-east-1a", "us-east-1b", "us-west-2a"]

for instance_id, name, zone in zip(instance_ids, instance_names, instance_zones):
    print(f"{name} ({instance_id}) in {zone}")
```

Output:
```
web-01 (i-0abc123) in us-east-1a
web-02 (i-0def456) in us-east-1b
db-01 (i-0ghi789) in us-west-2a
```

> **DSA note:** `zip` is the equivalent of "merge two arrays" or "traverse two lists in parallel" — like comparing two linked lists node by node.

### Using range

`range(start, stop, step)` generates a sequence of integers. By itself it doesn't create a list (it's lazy) — it creates a range object that generates values on demand.

```python
# 0 to 9 (stop is exclusive)
for i in range(10):
    print(i)  # prints 0, 1, 2, ..., 9

# Start and stop
for i in range(5, 10):
    print(i)  # prints 5, 6, 7, 8, 9

# Step
for i in range(0, 20, 3):
    print(i)  # prints 0, 3, 6, 9, 12, 15, 18

# Reverse
for i in range(10, 0, -1):
    print(i)  # prints 10, 9, 8, ..., 1
```

`range` is lazy — it doesn't allocate all values at once. `range(10**18)` is instant to create.

### Iterating over dict.items()

Dictionaries iterate over keys by default. Use `.items()` to get key-value pairs:

```python
aws_services = {
    "ec2": "compute",
    "s3": "storage",
    "rds": "database",
    "lambda": "serverless",
}

# Iterate over key-value pairs
for service, category in aws_services.items():
    print(f"AWS {service} is a {category} service")

# Just keys (default)
for service in aws_services:
    print(service)

# Just values
for category in aws_services.values():
    print(category)

# With index using enumerate
for idx, (service, category) in enumerate(aws_services.items(), start=1):
    print(f"{idx}. {service} -> {category}")
```

Output:
```
AWS ec2 is a compute service
AWS s3 is a storage service
AWS rds is a database service
AWS lambda is a serverless service
```

> **DSA note:** Iterating a dictionary is like traversing a hash map's key set. `dict.items()` is analogous to getting all (key, value) pairs in a map's entry set.

### Nested for loops

```python
# Matrix traversal — a core DSA pattern
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
]

for row_idx, row in enumerate(matrix):
    for col_idx, value in enumerate(row):
        print(f"matrix[{row_idx}][{col_idx}] = {value}")
```

Output:
```
matrix[0][0] = 1
matrix[0][1] = 2
...
matrix[2][2] = 9
```

> **DSA note:** Double nested loops over a 2D array (matrix) are the basis of dynamic programming grid problems (like unique paths, coin change), BFS on a grid, and many more. Know this cold.

---

## 3. while Loops

`while` loops repeat as long as a condition is `True`. Use when you don't know the number of iterations in advance — for example, waiting for a service to become healthy.

```python
attempt = 0
max_attempts = 5

while attempt < max_attempts:
    print(f"Attempt {attempt + 1}/{max_attempts}")
    attempt += 1
```

### Practical DevOps use: polling for service health

```python
def check_service_health():
    """Simulate a health check that eventually succeeds."""
    import random
    return random.random() > 0.7  # 30% chance of being healthy

attempts = 0
max_attempts = 10

while attempts < max_attempts:
    if check_service_health():
        print(f"Service is healthy after {attempts} retries")
        break
    attempts += 1
    print(f"Service not ready, retrying in 2s... (attempt {attempts})")
else:
    # Runs if loop completes without break — no break occurred
    print("Max retries exceeded, service unhealthy")
```

Output (varies):
```
Service not ready, retrying in 2s... (attempt 1)
Service not ready, retrying in 2s... (attempt 2)
Service is healthy after 3 retries
```

The `else` on a `while` loop is a unique Python feature — it runs when the condition becomes `False` naturally (not via `break`). Useful for "retry until success or exhaust attempts."

### Infinite while with break

```python
# Infinite loop — common in event loops, servers
counter = 0
while True:
    counter += 1
    if counter > 100:
        print("Counter exceeded 100, exiting")
        break
    if counter % 15 == 0:
        print(f"Counter at {counter}: FizzBuzz")
        continue  # skip rest of this iteration
    if counter % 3 == 0:
        print(f"Counter at {counter}: Fizz")
        continue
    if counter % 5 == 0:
        print(f"Counter at {counter}: Buzz")
        continue
```

---

## 4. The match Statement (Python 3.10+)

Python 3.10 introduced **structural pattern matching** with `match`. Think of it as a supercharged `switch` — it can destructure data, bind variables, use guards (if conditions), and match on types. This is essential for writing state machines, parsers, and dispatch tables.

### Basic match

```python
def process_aws_resource_state(state: str) -> str:
    match state:
        case "pending":
            return "Resource is being created"
        case "running":
            return "Resource is active and operational"
        case "stopping":
            return "Resource is shutting down"
        case "stopped":
            return "Resource is offline"
        case "terminated":
            return "Resource has been deleted"
        case _:
            return f"Unknown state: {state}"
```

### Match with guards (if conditions)

Add `if` after a pattern to add an extra condition:

```python
def describe_instance(instance):
    match instance:
        case {"type": "t3.micro", "zone": zone} if zone.startswith("us-east"):
            return f"us-east micro instance in {zone}"
        case {"type": "t3.micro", "zone": zone}:
            return f"Micro instance in {zone}"
        case {"type": t, "vcpu": v} if v >= 8:
            return f"High-CPU instance type: {t}"
        case {"type": t}:
            return f"Other instance type: {t}"
        case _:
            return "Unknown instance format"
```

### Match with multiple values

```python
def categorize_http_status(code: int):
    match code:
        case 200 | 201 | 204:
            return "Success"
        case 301 | 302 | 307:
            return "Redirect"
        case 400 | 422:
            return "Client error (bad request)"
        case 401 | 403:
            return "Auth error"
        case 500 | 502 | 503:
            return "Server error"
        case _:
            return f"Unexpected status code: {code}"

print(categorize_http_status(200))  # Success
print(categorize_http_status(404))  # Unexpected status code: 404
```

### State machine example (DevOps use case)

A real-world use of `match` is implementing a state machine for processing AWS resource lifecycle events:

```python
from enum import Enum
from typing import Dict, Any

class ResourceEvent(Enum):
    CREATE = "create"
    START = "start"
    STOP = "stop"
    TERMINATE = "terminate"
    HEALTH_CHECK = "health_check"

def handle_resource_event(event: ResourceEvent, resource_state: Dict[str, Any]):
    current_state = resource_state.get("state", "stopped")
    health_score = resource_state.get("health_score", 0.0)

    match (event, current_state, health_score):
        case (ResourceEvent.CREATE, "stopped", _):
            return "Scheduling resource creation"
        case (ResourceEvent.START, "stopped", _):
            return "Starting stopped resource"
        case (ResourceEvent.STOP, "running", _):
            return "Initiating graceful shutdown"
        case (ResourceEvent.TERMINATE, _, _):
            return "Scheduling resource termination"
        case (ResourceEvent.HEALTH_CHECK, "running", h) if h >= 0.8:
            return f"Resource healthy (score: {h:.2f})"
        case (ResourceEvent.HEALTH_CHECK, "running", h) if h < 0.8:
            return f"Resource unhealthy, auto-healing (score: {h:.2f})"
        case (ResourceEvent.HEALTH_CHECK, state, _):
            return f"Cannot health-check in state: {state}"
        case _:
            return f"Unhandled: event={event.value}, state={current_state}, health={health_score}"

# Simulate event handling
resource = {"state": "running", "health_score": 0.95}
print(handle_resource_event(ResourceEvent.HEALTH_CHECK, resource))
# Output: Resource healthy (score: 0.95)

resource = {"state": "running", "health_score": 0.3}
print(handle_resource_event(ResourceEvent.HEALTH_CHECK, resource))
# Output: Resource unhealthy, auto-healing (score: 0.30)
```

> **DSA note:** State machines are used in graph traversal (visit states, transition on edges), game AI (Pac-Man ghost states), and network protocol implementation. `match` makes them readable.

---

## 5. break, continue, pass

### break — exit the loop immediately

```python
# Find the first EC2 instance that is not healthy
instance_health = [
    ("i-0abc123", "healthy"),
    ("i-0def456", "unhealthy"),
    ("i-0ghi789", "healthy"),
]

for instance_id, status in instance_health:
    if status == "unhealthy":
        print(f"Found unhealthy instance: {instance_id}")
        break  # Stop searching once found

# After break, execution continues here
print("Search complete")
```

### continue — skip to next iteration

```python
# Process all instances except unhealthy ones
for instance_id, status in instance_health:
    if status == "unhealthy":
        continue  # Skip unhealthy, move to next
    print(f"Processing {instance_id} (status: {status})")

# Output:
# Processing i-0abc123 (status: healthy)
# Processing i-0ghi789 (status: healthy)
```

### pass — do nothing (placeholder)

`pass` is a null operation. It exists because Python requires a statement after `if/elif/else`, `loop`, `function`, or `class` bodies — you can't have an empty block.

```python
def process_events(events):
    for event in events:
        if event.startswith("DEBUG"):
            pass  # TODO: implement debug logging later
        elif event.startswith("ERROR"):
            print(f"ERROR: {event}")
        else:
            print(f"INFO: {event}")
```

Without `pass`, you'd get a syntax error:
```
IndentationError: expected an indented block
```

### break with else on for loops

Python loops have an `else` clause that runs when the loop completes **without** hitting a `break`. This is used for "search not found" scenarios:

```python
security_groups = ["sg-01", "sg-02", "sg-03"]
target_sg = "sg-05"

for sg in security_groups:
    if sg == target_sg:
        print(f"Found target security group: {sg}")
        break
else:
    # Only runs if no break occurred
    print(f"Security group {target_sg} not found — creating it")
    # In real code: create_sg(target_sg)
```

> **DSA note:** The `for...else` pattern is like a "complete traversal" check — if you went through all elements and didn't find what you wanted, handle the "not found" case. Useful in search problems.

---

## 6. Ternary Expression (Conditional Expression)

A one-liner conditional expression. Syntax: `value_if_true if condition else value_if_false`

```python
# Basic
health = 95
status = "healthy" if health >= 80 else "unhealthy"
print(status)  # healthy

# In lambda
is_critical = lambda msg: "CRITICAL" if "CRITICAL" in msg else "INFO"
print(is_critical("CRITICAL: disk full"))   # CRITICAL
print(is_critical("INFO: service started"))  # INFO

# With lambda and multiple conditions
priority = lambda code: "HIGH" if code >= 500 else ("MEDIUM" if code >= 400 else "LOW")
print(priority(502))  # HIGH
print(priority(404))  # MEDIUM
print(priority(200))  # LOW
```

### Chained ternary — use sparingly

```python
# But be careful — readability drops fast
category = "2xx" if 200 <= code < 300 else "3xx" if 300 <= code < 400 else "4xx" if 400 <= code < 500 else "5xx"

# Better: use match (Python 3.10+) for this
match code:
    case c if 200 <= c < 300:
        category = "2xx"
    case c if 300 <= c < 400:
        category = "3xx"
    case c if 400 <= c < 500:
        category = "4xx"
    case _:
        category = "5xx"
```

---

## 7. Exercises

### Exercise 1: Implement a simple state machine with match (AWS resource state processor)

Build a function that processes AWS resource state transitions using `match` statement. Handle these transitions:
- `pending` → `running`: log "Resource now active"
- `running` → `stopping` → `stopped`: log each transition
- `running` → `terminating` → `terminated`: log "Resource being destroyed"
- Any other transition: log "Unknown transition"

Also implement a function `can_transition(current_state, target_state)` that returns whether a given transition is valid:

```python
# Valid transitions:
# stopped → pending, running
# pending → running, stopped
# running → stopping, terminating
# stopping → stopped, running
# terminating → terminated
# terminated → (nothing, terminal state)
```

Verify your state machine with test cases.

### Exercise 2: Use enumerate to number log lines with line numbers

Given this raw log output, add line numbers and classify each line by log level:

```python
raw_logs = """
[2026-06-04 10:15:23] INFO: Nginx started on port 80
[2026-06-04 10:15:24] DEBUG: Loading configuration from /etc/app/config.yaml
[2026-06-04 10:15:25] WARNING: Config key 'retries' not found, using default: 3
[2026-06-04 10:15:26] ERROR: Failed to connect to database at localhost:5432
[2026-06-04 10:15:27] INFO: Retrying connection (attempt 1/3)
[2026-06-04 10:15:28] ERROR: Failed to connect to database at localhost:5432
[2026-06-04 10:15:29] INFO: Retrying connection (attempt 2/3)
[2026-06-04 10:15:30] INFO: Database connection established successfully
[2026-06-04 10:15:31] DEBUG: Connection pool size: 10
[2026-06-04 10:15:32] INFO: Application ready
""".strip().split("\n")

# Output format:
# [001] [INFO]  [2026-06-04 10:15:23] Nginx started on port 80
# [002] [DEBUG] [2026-06-04 10:15:24] Loading configuration from /etc/app/config.yaml
# ... etc
```

Also count the total errors and warnings.

### Exercise 3: Process a list of IPs with conditional filters

You have a list of IP addresses from a security scan, some marked as "clean" and some as "suspicious":

```python
ip_records = [
    {"ip": "10.0.1.15", "status": "clean", "country": "US"},
    {"ip": "192.168.1.50", "status": "suspicious", "country": "CN"},
    {"ip": "172.16.0.100", "status": "clean", "country": "US"},
    {"ip": "203.0.113.25", "status": "suspicious", "country": "RU"},
    {"ip": "10.0.1.20", "status": "clean", "country": "US"},
    {"ip": "198.51.100.5", "status": "clean", "country": "DE"},
    {"ip": "192.168.1.100", "status": "suspicious", "country": "CN"},
    {"ip": "10.0.1.30", "status": "clean", "country": "US"},
]

# Task: using for loops, conditionals, and enumerate/zip/range:
# 1. Extract all suspicious IPs
# 2. Extract all non-US IPs
# 3. Find the first suspicious non-US IP (use break)
# 4. Count how many clean US IPs there are (use continue)
# 5. Using zip, pair each IP with a "risk score" (random or computed)
# 6. Using range, simulate pagination — process IPs in batches of 3
```

For each task, show the result and explain the approach. Bonus: use a ternary to categorize risk level.

---

## Key Takeaways

1. **`if/elif/else`** — your bread and butter. Know truthiness rules.
2. **`for` loops** — iterate anything. `enumerate` for index+value, `zip` for parallel iteration, `dict.items()` for key-value pairs, `range` for numeric sequences.
3. **`while`** — use when you don't know iteration count upfront. Remember the `else` clause.
4. **`match`** (Python 3.10+) — structural pattern matching. Use for state machines, parsers, dispatch tables. Much more powerful than `switch`.
5. **`break`** exits a loop immediately. **`continue`** skips to the next iteration. **`pass`** is a no-op placeholder.
6. **Ternary** — `val_if_true if condition else val_if_false` — use for simple one-liners, not complex logic.
7. **DSA foundation** — array traversal = `for item in arr`. Tree traversal = `for child in node.children`. Graph traversal = `for neighbor in node.neighbors`. Everything builds from here.

---

## What's Next

Python 101.3 covers **functions** — the building blocks of modular code. You'll learn about arguments, return values, scope (LEGB rule), closures (critical for understanding dynamic programming), and decorators (the foundation for memoization and caching).