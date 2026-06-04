# Python 101.3 — Functions

**Module:** Python 101.3  
**Goal:** Master `def` functions, lambda, `*args`/`**kwargs`, return values, scope (LEGB), closures (including late binding trap), and decorators (including `@staticmethod`, `@classmethod`, `@property`), and `functools.lru_cache` as a bridge to dynamic programming memoization.  
**DSA relevance:** `lru_cache` IS memoization — the first building block of dynamic programming. Closures explain why DP stores subproblem results.  
**DevOps relevance:** `@retry` decorator for API resilience, `@timer` for profiling, `@lru_cache` for expensive config lookups, decorators for logging and auth.

---

## 1. Defining Functions with `def`

A function packages reusable logic. Python functions are first-class objects — they can be passed around, returned, assigned to variables.

```python
def greet(name: str) -> str:
    """Return a greeting string for the given name.
    
    Args:
        name: The person's name.
        
    Returns:
        A greeting string.
    """
    return f"Hello, {name}!"


message = greet("Alice")
print(message)  # Hello, Alice!
```

### Functions are objects

```python
# Assign a function to a variable
say_hello = greet
print(say_hello("Bob"))  # Hello, Bob!

# Pass a function to another function
def apply_twice(func, value):
    return func(func(value))

result = apply_twice(greet, "Charlie")
print(result)  # Hello, Hello, Charlie!!
```

### Docstrings

Always document your functions. Python has a convention:

```python
def calculate_net_price(amount: float, tax_rate: float, discount: float = 0.0) -> float:
    """Calculate the net price after tax and discount.
    
    Args:
        amount: The original price amount.
        tax_rate: The tax rate as a decimal (e.g., 0.08 for 8%).
        discount: The discount amount (default 0.0).
        
    Returns:
        The net price after tax and discount.
        
    Example:
        >>> calculate_net_price(100.0, 0.08, 10.0)
        97.2
    """
    gross = amount + (amount * tax_rate)
    return gross - discount
```

---

## 2. Arguments: positional, keyword, defaults

### Positional arguments

The most basic kind. Order matters.

```python
def deploy_service(name: str, region: str, replicas: int):
    print(f"Deploying {name} in {region} with {replicas} replicas")

deploy_service("api-gateway", "us-east-1", 3)       # All positional
deploy_service("api-gateway", region="us-east-1", replicas=3)  # Mixed
```

### Default argument values

```python
def create_s3_bucket(name: str, region: str = "us-east-1", versioning: bool = False):
    print(f"Creating bucket '{name}' in {region}, versioning={versioning}")

create_s3_bucket("my-app-logs")                              # Uses defaults
create_s3_bucket("my-app-logs", versioning=True)             # Override last default
create_s3_bucket("my-app-logs", "eu-west-1", True)           # Override all
```

### Default argument pitfall (mutable defaults)

**Never use mutable objects as default arguments.** This is a classic Python footgun.

```python
# WRONG — mutable default is shared across calls
def add_log_entry(message, logs=[]):  # DON'T DO THIS
    logs.append(message)
    return logs

a = add_log_entry("first")
print(a)  # ['first']
b = add_log_entry("second")
print(b)  # ['first', 'second']  # Oops! Shared list!

# CORRECT — use None and initialize inside
def add_log_entry(message, logs=None):
    if logs is None:
        logs = []
    logs.append(message)
    return logs

a = add_log_entry("first")
print(a)  # ['first']
b = add_log_entry("second")
print(b)  # ['second']  # Correct — fresh list each call
```

> **Why does this happen?** Default argument values are evaluated once at function definition time, not at call time. The list `[]` is created once when `def` executes and shared.

---

## 3. `*args` and `**kwargs` — Variable Arguments

### `*args` — positional variable arguments

Collects any number of positional arguments into a tuple.

```python
def sum_all(*numbers):
    """Sum any number of arguments."""
    total = 0
    for num in numbers:
        total += num
    return total

print(sum_all(1, 2, 3))           # 6
print(sum_all(10, 20, 30, 40))    # 100
print(sum_all())                   # 0
```

### `**kwargs` — keyword variable arguments

Collects any number of keyword arguments into a dictionary.

```python
def configure_service(name, **config):
    """Accept arbitrary configuration options as keyword args."""
    print(f"Service: {name}")
    for key, value in config.items():
        print(f"  {key} = {value}")

configure_service("nginx", port=8080, workers=4, timeout=30)
# Output:
# Service: nginx
#   port = 8080
#   workers = 4
#   timeout = 30
```

### Combining `*args` and `**kwargs`

```python
def proxy_request(endpoint, *headers, timeout=30, **query_params):
    """Demonstrate all argument types combined."""
    print(f"Endpoint: {endpoint}")
    print(f"Timeout: {timeout}")
    print(f"Headers: {headers}")
    print(f"Query params: {query_params}")

proxy_request("/api/users", "Authorization: Bearer xyz", "X-Request-ID: 123",
              timeout=60, page=1, limit=10)
# Output:
# Endpoint: /api/users
# Timeout: 60
# Headers: ('Authorization: Bearer xyz', 'X-Request-ID: 123')
# Query params: {'page': 1, 'limit': 10}
```

### Unpacking with `*` and `**`

The reverse: spread a list/tuple into positional args, or a dict into keyword args.

```python
def connect(host, port, user, password):
    print(f"Connecting to {user}@{host}:{port}")

config = {"host": "db.example.com", "port": 5432, "user": "admin", "password": "secret"}
connect(**config)  # Unpack dict as keyword arguments

ports = [22, 80, 443, 8080]
for port in ports:
    connect(host="server.example.com", port=port, user="deploy", password="xxx")
```

---

## 4. Return Values — Multiple Returns as Tuples

Python functions can return multiple values as a tuple. This is used constantly in practice.

```python
def get_instance_info(instance_id):
    """Return multiple values as a tuple."""
    region = "us-east-1"
    availability_zone = "us-east-1a"
    instance_type = "t3.micro"
    state = "running"
    return region, availability_zone, instance_type, state

# Unpack into separate variables
region, az, itype, state = get_instance_info("i-0abc123")
print(f"Region: {region}, AZ: {az}, Type: {itype}, State: {state}")
# Region: us-east-1, AZ: us-east-1a, Type: t3.micro, State: running

# Or keep as tuple
info = get_instance_info("i-0abc123")
print(info)  # ('us-east-1', 'us-east-1a', 't3.micro', 'running')
print(info[0])  # us-east-1
```

### Common patterns in the standard library

```python
# divmod — returns quotient and remainder
q, r = divmod(17, 5)
print(f"17 // 5 = {q}, 17 % 5 = {r}")  # 17 // 5 = 3, 17 % 5 = 2

# enumerate — returns (index, value)
for i, line in enumerate(lines, start=1):
    print(f"{i}: {line}")

# os.path.split — returns (head, tail)
import os.path
dirpath, filename = os.path.split("/etc/nginx/nginx.conf")
print(f"Directory: {dirpath}, File: {filename}")  # Directory: /etc/nginx, File: nginx.conf
```

---

## 5. Scope — The LEGB Rule

Python resolves names using the LEGB rule: **Local → Enclosing → Global → Built-in**.

```python
# B — Built-in (len, print, range, etc.)
# G — Global (module level)
# E — Enclosing (outer function for nested functions)
# L — Local (inside the current function)

# Example demonstrating all four levels

name = "global"  # G

def outer():
    name = "enclosing"  # E

    def inner():
        name = "local"  # L
        print(f"Inside inner: {name}")  # Finds 'local' first
        print(f"Enclosing still: {name}")  # Writable for clarity
        # To modify enclosing scope (rare): use 'nonlocal'

    inner()
    print(f"Inside outer: {name}")  # Finds 'enclosing'

outer()
print(f"In global scope: {name}")  # Finds 'global'

# Output:
# Inside inner: local
# Inside outer: enclosing
# In global scope: global
```

### Modifying global variables

Use `global` keyword to modify a global variable from inside a function. Use `nonlocal` to modify an enclosing function's variable.

```python
counter = 0  # Global

def increment():
    global counter  # Declare intent to modify global
    counter += 1

increment()
increment()
print(counter)  # 2
```

```python
def outer():
    count = 0  # Enclosing

    def inner():
        nonlocal count  # Modify enclosing scope's variable
        count += 1
        return count

    return inner

counter_fn = outer()
print(counter_fn())  # 1
print(counter_fn())  # 2
print(counter_fn())  # 3
```

> **DevOps note:** Global variables are generally discouraged — they make testing and concurrency harder. But understanding scope is essential for debugging and for understanding how decorators and closures work.

---

## 6. Closures — and the Late Binding Trap

A **closure** is a function that captures (closes over) variables from its enclosing scope. This is what allows DP to store subproblem results — the function "remembers" the data it needs.

```python
def make_multiplier(factor):
    """Factory function — returns a function that multiplies by factor."""
    def multiplier(x):
        return x * factor
    return multiplier

# Create specialized functions
double = make_multiplier(2)
triple = make_multiplier(3)
power_of_10 = make_multiplier(10)

print(double(5))       # 10
print(triple(5))       # 15
print(power_of_10(5))  # 50
```

The `multiplier` function **closes over** the `factor` variable. Even after `make_multiplier` returns, the `factor` value is preserved inside each created multiplier.

### The late binding trap — CRITICAL for closures

This is one of Python's most notorious traps. Closures capture variables, not values. When the inner function is finally called, it looks up the variable's value **at call time**, not at definition time.

```python
# WRONG — late binding bug
def create_multipliers():
    multipliers = []
    for i in range(1, 4):  # i = 1, 2, 3
        multipliers.append(lambda x: x * i)  # Captures the variable 'i', not its value
    return multipliers

funcs = create_multipliers()
print(funcs[0](10))  # 30 — not 10!
print(funcs[1](10))  # 30
print(funcs[2](10))  # 30

# Why? At call time, i = 3 (final value). All three functions share the same 'i'.
```

**Fix**: Capture the value at definition time using a default argument.

```python
# CORRECT — capture value at creation time
def create_multipliers_fixed():
    multipliers = []
    for i in range(1, 4):
        multipliers.append(lambda x, factor=i: x * factor)  # default captures current value
    return multipliers

funcs = create_multipliers_fixed()
print(funcs[0](10))  # 10 — correct!
print(funcs[1](10))  # 20
print(funcs[2](10))  # 30
```

### Why this matters for DSA — closures are DP's foundation

Dynamic programming stores subproblem results in a table (memoization). Closures give you a way to "remember" results — each DP state is a closure capturing the memo table.

```python
# Simplified DP memoization concept using a closure
def make_memoized_fib():
    cache = {}  # The "memo table" — enclosed in the closure

    def fib(n):
        if n in cache:
            return cache[n]  # Return cached result
        if n <= 1:
            return n
        result = fib(n - 1) + fib(n - 2)  # Recursive calls share the cache
        cache[n] = result
        return result

    return fib

fib_closure = make_memoized_fib()
print(fib_closure(100))  # 354224848179261915075 — instant, not exponential time
```

The closure `fib` "closes over" `cache` — it remembers the memo table across all calls. This is exactly how `@lru_cache` works internally.

---

## 7. Decorators — Basics

A decorator is a function that wraps another function to add behavior without modifying it. The `@decorator` syntax is syntactic sugar for `fn = decorator(fn)`.

```python
# A decorator takes a function and returns a new function
def log_calls(func):
    """Decorator that logs every call to the wrapped function."""
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}{args}, {kwargs}")
        result = func(*args, **kwargs)
        print(f"{func.__name__} returned {result}")
        return result
    return wrapper

@log_calls
def add(a, b):
    return a + b

print(add(3, 4))
# Output:
# Calling add(3, 4), {}
# add returned 7
# 7
```

### `@retry` decorator — DevOps use case

The classic resilience pattern — retry on failure with configurable attempts and delay.

```python
import time
import functools

def retry(max_attempts=3, delay=1.0, exceptions=(Exception,)):
    """Retry decorator — retry a function on exception up to max_attempts.
    
    Args:
        max_attempts: Maximum number of attempts (default 3)
        delay: Seconds to wait between retries (default 1.0)
        exceptions: Tuple of exceptions to catch (default all)
    """
    def decorator(func):
        @functools.wraps(func)  # Preserve original function metadata
        def wrapper(*args, **kwargs):
            last_exception = None
            for attempt in range(1, max_attempts + 1):
                try:
                    return func(*args, **kwargs)
                except exceptions as e:
                    last_exception = e
                    if attempt < max_attempts:
                        print(f"Attempt {attempt}/{max_attempts} failed: {e}. Retrying in {delay}s...")
                        time.sleep(delay)
                    else:
                        print(f"All {max_attempts} attempts failed.")
            raise last_exception  # Re-raise last exception after all retries exhausted
        return wrapper
    return decorator

# Usage
@retry(max_attempts=3, delay=0.5)
def call_api(url):
    """Simulate an API call that might fail."""
    import random
    if random.random() < 0.7:
        raise ConnectionError("Network timeout")
    return {"status": "ok", "data": [1, 2, 3]}

# Test it
for i in range(5):
    print(f"\n--- Attempt {i+1} ---")
    try:
        result = call_api("https://api.example.com/data")
        print(f"Success: {result}")
    except ConnectionError as e:
        print(f"Failed: {e}")
```

### `@timer` decorator — profiling

```python
import time
import functools

def timer(func):
    """Measure execution time of a function."""
    @functools.wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        elapsed = time.perf_counter() - start
        print(f"{func.__name__} took {elapsed:.4f}s")
        return result
    return wrapper

@timer
def slow_operation(n):
    """Simulate a slow operation."""
    total = sum(i * i for i in range(n))
    return total

slow_operation(1_000_000)
# slow_operation took 0.0452s
```

### Chaining decorators

```python
@log_calls  # Applied second (outer decorator runs first)
@timer     # Applied first (inner decorator runs first)
@retry(max_attempts=2)
def fetch_config(key):
    """Fetch configuration with retry and timing."""
    import random
    if random.random() < 0.5:
        raise TimeoutError("Config server not responding")
    return {"key": key, "value": "some-value"}
```

Execution order: `fetch_config` → `retry` → `timer` → `log_calls`. On return: `log_calls` → `timer` → `retry` → `fetch_config`.

---

## 8. Built-in Decorators: `@staticmethod`, `@classmethod`, `@property`

### `@staticmethod` — method bound to class, not instance

Does not receive `self` or `cls`. Call via class or instance.

```python
class Logger:
    @staticmethod
    def log(message, level="INFO"):
        """Log a message at the given level."""
        print(f"[{level}] {message}")

# Call without an instance
Logger.log("Application started")
Logger.log("Critical error", "ERROR")
```

### `@classmethod` — method receives the class itself as first argument

Used for alternative constructors and factory methods.

```python
class AWSInstance:
    def __init__(self, instance_id, instance_type):
        self.instance_id = instance_id
        self.instance_type = instance_type

    @classmethod
    def from_aws_response(cls, data):
        """Create an instance from an AWS API response dict."""
        return cls(
            instance_id=data["InstanceId"],
            instance_type=data["InstanceType"],
        )

    @classmethod
    def create_spot_instance(cls, instance_type, max_price):
        """Factory method for spot instances."""
        instance_id = f"spot-{instance_type}-{max_price}"
        return cls(instance_id, instance_type)

# Use alternative constructor
aws_data = {"InstanceId": "i-0abc123", "InstanceType": "t3.micro"}
instance = AWSInstance.from_aws_response(aws_data)
print(instance.instance_id)  # i-0abc123

spot = AWSInstance.create_spot_instance("t3.large", 0.05)
print(spot.instance_id)  # spot-t3.large-0.05
```

### `@property` — turn a method into a read-only attribute

```python
class EC2Instance:
    def __init__(self, instance_id, instance_type, state):
        self.instance_id = instance_id
        self._state = state  # Private attribute

    @property
    def state(self):
        """Read-only property — computed from internal state."""
        return self._state

    @property
    def is_running(self):
        return self._state == "running"

    @property
    def summary(self):
        return f"{self.instance_id} ({self.instance_type}) - {self._state}"

instance = EC2Instance("i-0abc123", "t3.micro", "running")
print(instance.state)     # running (as attribute, not method call)
print(instance.is_running)  # True
print(instance.summary)   # i-0abc123 (t3.micro) - running

# instance.state = "stopped"  # AttributeError: property 'state' has no setter
```

---

## 9. functools.lru_cache — Memoization and DP

`functools.lru_cache` is a built-in memoization decorator. **Memoization = DP's core technique.** If you understand why `@lru_cache` makes recursive Fibonacci fast, you understand DP.

### Fibonacci without memoization (exponential — TOO SLOW)

```python
import time

def fib_naive(n):
    """Naive recursive fib — O(2^n) time complexity."""
    if n <= 1:
        return n
    return fib_naive(n - 1) + fib_naive(n - 2)

# Time it
start = time.perf_counter()
result = fib_naive(35)  # Already slow
elapsed = time.perf_counter() - start
print(f"fib_naive(35) = {result}, time = {elapsed:.4f}s")
# fib_naive(35) = 9227465, time = ~2.5s (grows exponentially)
```

### Fibonacci with `@lru_cache` (linear — INSTANT)

```python
import time
import functools

@functools.lru_cache(maxsize=None)  # None = unlimited cache
def fib_cached(n):
    """Memoized recursive fib — O(n) time complexity."""
    if n <= 1:
        return n
    return fib_cached(n - 1) + fib_cached(n - 2)

start = time.perf_counter()
result = fib_cached(100)  # No problem
elapsed = time.perf_counter() - start
print(f"fib_cached(100) = {result}, time = {elapsed:.6f}s")
# fib_cached(100) = 354224848179261915075, time = 0.000025s
```

### See the cache in action

```python
@functools.lru_cache(maxsize=128)
def expensive_config_lookup(env, region, service):
    """Simulate an expensive config lookup (e.g., from Parameter Store, Consul)."""
    # Pretend this takes 100ms
    return {"env": env, "region": region, "service": service, "version": "1.0"}

# First call — cache miss
print(expensive_config_lookup("prod", "us-east-1", "api"))
print(f"Cache info: {expensive_config_lookup.cache_info()}")
# CacheInfo(hits=0, misses=1, maxsize=128, currsize=1)

# Second call with same args — cache hit
print(expensive_config_lookup("prod", "us-east-1", "api"))
print(f"Cache info: {expensive_config_lookup.cache_info()}")
# CacheInfo(hits=1, misses=1, maxsize=128, currsize=1)

# Different args — cache miss
print(expensive_config_lookup("prod", "us-west-2", "api"))
print(f"Cache info: {expensive_config_lookup.cache_info()}")
# CacheInfo(hits=1, misses=2, maxsize=128, currsize=2)
```

### `lru_cache` with `maxsize` and manual invalidation

```python
@functools.lru_cache(maxsize=1024)
def get_deployment_config(cluster):
    """Cached deployment config — invalidated on TTL or manually."""
    return fetch_from_consul(cluster)

# Clear the cache when config changes
def reload_config(cluster):
    get_deployment_config.cache_clear()
    return get_deployment_config(cluster)
```

### `lru_cache` key — must be hashable

`lru_cache` uses arguments as dictionary keys, so arguments must be hashable (no lists or dicts as args).

```python
@functools.lru_cache
def bad_example(config_dict):  # dict is not hashable — won't cache
    pass

# Fix: use a frozenset or tuple representation
@functools.lru_cache
def good_example(region, service, env):  # strings and tuples are hashable
    pass
```

---

## 10. Exercises

### Exercise 1: Write a `@retry` decorator from scratch

Implement a retry decorator that:
1. Accepts `max_attempts` (default 3) and `delay` (default 1.0 seconds)
2. Only retries on specific exceptions (configurable via `exceptions` parameter)
3. Logs each attempt with attempt number and exception message
4. After exhausting retries, re-raises the last exception
5. Preserves the original function's name and docstring using `@functools.wraps`
6. Has a `cache_clear()` method (delegates to the underlying lru_cache if using it)

Test it with a function that fails 2 times then succeeds, and a function that always fails.

```python
@retry(max_attempts=3, delay=0.1, exceptions=(ConnectionError,))
def unreliable_api_call():
    global attempt_count
    attempt_count += 1
    if attempt_count < 3:
        raise ConnectionError("Simulated network failure")
    return "Success!"

attempt_count = 0
print(unreliable_api_call())  # Should retry 2 times then succeed
```

### Exercise 2: Use `lru_cache` to memoize fibonacci — show speed difference vs naive

```python
import functools
import time

# 1. Implement naive fib (must be slow for n=40+)
# 2. Implement cached fib using @functools.lru_cache
# 3. Compare execution times for n = 35, 40, 45
# 4. Print the cache info after each cached call

# Bonus: implement fib using a manual closure-based memo table
# (without @lru_cache) to demonstrate the connection between
# closures and DP memoization

def fib_with_manual_memo():
    memo = {}  # Manual memo table in closure

    def fib(n):
        # TODO: implement with memo lookup
        pass
    return fib

# Show timing comparison table
# n=35 naive vs cached
# n=40 naive vs cached
# n=45 naive vs cached (naive will take minutes)
```

### Exercise 3: Write a closure that tracks how many times a function was called

Implement a function factory `make_counter()` that:
1. Returns a counter function that increments and returns the call count
2. Uses a closure to store the count (enclosed variable)
3. Also returns a reset function to reset the counter

```python
counter, reset = make_counter()

print(counter())  # 1
print(counter())  # 2
print(counter())  # 3
reset()
print(counter())  # 1 (reset!)
```

Then implement `make_call_tracker(func)` that:
1. Takes any function as input
2. Returns a wrapper that tracks: total calls, successful calls, failed calls
3. Provides a `get_stats()` method returning a dict
4. Bonus: also track per-argument-pattern calls (using a nested dict with args as keys)

```python
@make_call_tracker
def sometimes_fails(x):
    import random
    if random.random() < 0.5:
        raise ValueError("Random failure")
    return x * 2

# Run it several times
for _ in range(10):
    try:
        sometimes_fails(5)
    except:
        pass

stats = sometimes_fails.get_stats()
print(f"Total: {stats['total']}, Success: {stats['success']}, Failure: {stats['failure']}")
```

---

## Key Takeaways

1. **Functions are first-class** — assign to variables, pass as arguments, return from functions.
2. **`*args` and `**kwargs`** — flexible function signatures that accept any number of arguments.
3. **Multiple returns = tuple** — Python's way to return multiple values cleanly.
4. **LEGB scope** — Local → Enclosing → Global → Built-in. Use `global`/`nonlocal` sparingly.
5. **Closures** — functions that capture enclosing scope. The late binding trap: capture values at definition time, not variable references.
6. **Decorators** — wrap functions with behavior. `@functools.wraps` preserves metadata.
7. **`@staticmethod`** — method that doesn't need instance. **`@classmethod`** — factory methods. **`@property`** — computed attributes.
8. **`lru_cache` = memoization = DP's foundation** — understand this connection.
9. **Write real decorators** — `@retry` for API resilience, `@timer` for profiling, `@log_calls` for debugging.

---

## What's Next

Python 101.4 covers **data structures** — list, dict, set, tuple, and the `collections` module. These are your building blocks for all later DSA work. Arrays = lists. Hash maps = dicts. Sets for membership. Stacks and queues from collections.deque.