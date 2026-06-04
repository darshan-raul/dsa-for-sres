# Recursion Fundamentals

Recursion is one of the most foundational concepts in computer science and programming. It appears everywhere — from algorithm design to system architecture. Mastering recursion means understanding how a simple function can call itself to solve complex problems by breaking them into smaller, manageable pieces.

This guide covers recursion from first principles through practical applications in both algorithms and DevOps contexts.

---

## 1. The Three Laws of Recursion

Every recursive algorithm must obey three laws. Violating any one of them causes infinite recursion or incorrect results.

### Law 1: A Recursive Algorithm Must Have a Base Case

A base case is the terminating condition that stops the recursion. Without it, the function calls itself forever (or until the stack overflows).

```python
# Base case: when n reaches 0, we stop
def countdown(n):
    if n <= 0:          # <-- base case
        print("Done!")
        return
    print(n)
    countdown(n - 1)
```

### Law 2: A Recursive Algorithm Must Make Progress Toward the Base Case

Each recursive call must move the problem closer to the base case. If the parameter doesn't change (or doesn't change in the right direction), you get infinite recursion.

```python
# Makes progress: n decreases by 1 each call
def countdown(n):
    if n <= 0:
        return
    print(n)
    countdown(n - 1)   # <-- n gets smaller, moving toward base case

# BROKEN: n never changes → infinite recursion!
def broken(n):
    if n <= 0:
        return
    print(n)
    broken(n)          # <-- same n, never progresses!
```

### Law 3: A Recursive Algorithm Must Call Itself

This is the definition of recursion — the function references itself by name.

```python
def factorial(n):
    if n == 0:          # base case
        return 1
    return n * factorial(n - 1)  # calls itself
```

### Putting It All Together: The Classic Recursive Pattern

```python
def solve(problem):
    # Base case: smallest version of the problem is trivially solvable
    if is_base_case(problem):
        return solve_base_case(problem)
    
    # Make progress: break into subproblems
    subproblem = reduce(problem)
    
    # Recursive case: solve subproblem, combine results
    result = solve(subproblem)
    return combine(result)
```

---

## 2. Call Stack Mechanics

Understanding how the call stack works is essential for debugging recursion and reasoning about its efficiency.

### What Happens When You Call a Function

When you call a function, the runtime allocates a **stack frame** — a chunk of memory that stores:

- The function's local variables
- The return address (where execution should continue after the function returns)
- The parameters passed to the function

When function `A` calls function `B`, `A`'s frame stays on the stack while `B` runs. When `B` returns, its frame is popped off, and execution resumes in `A`.

### Python Example: Call Stack Visualization

```python
def a(x):
    print(f"Entering a({x})")
    b(x + 1)
    print(f"Leaving a({x})")

def b(y):
    print(f"Entering b({y})")
    c(y + 1)
    print(f"Leaving b({y})")

def c(z):
    print(f"Entering c({z})")
    print(f"Leaving c({z})")

a(0)
```

Output:
```
Entering a(0)
Entering b(1)
Entering c(2)
Leaving c(2)
Leaving b(1)
Leaving a(0)
```

The call stack at the deepest point looks like:

```
+------+
| c(2) |  ← top of stack (currently executing)
+------+
| b(1) |
+------+
| a(0) |
+------+
```

### Go Example: Stack Frames in Go

Go also uses a stack per goroutine, but it's dynamically sized and grows as needed.

```go
package main

import "fmt"

func a(x int) {
    fmt.Printf("Entering a(%d)\n", x)
    b(x + 1)
    fmt.Printf("Leaving a(%d)\n", x)
}

func b(y int) {
    fmt.Printf("Entering b(%d)\n", y)
    c(y + 1)
    fmt.Printf("Leaving b(%d)\n", y)
}

func c(z int) {
    fmt.Printf("Entering c(%d)\n", z)
    fmt.Printf("Leaving c(%d)\n", z)
}

func main() {
    a(0)
}
```

Output:
```
Entering a(0)
Entering b(1)
Entering c(2)
Leaving c(2)
Leaving b(1)
Leaving a(0)
```

### Stack Frame Lifecycle for Recursive Factorial

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)

# Call: factorial(3)
# Stack buildup:
#   factorial(3) → calls factorial(2)
#     factorial(2) → calls factorial(1)
#       factorial(1) → returns 1 (base case, frame popped)
#       factorial(2) multiplies: 2 * 1 = 2, returns 2 (frame popped)
#     factorial(3) multiplies: 3 * 2 = 6, returns 6 (frame popped)
# Final result: 6
```

Each recursive call adds a frame. When the base case returns, frames unwind (pop) in reverse order.

### Memory View of Recursive Factorial Stack

```
factorial(3) called
  n=3, calls factorial(2), WAITS for result
  +------------------+
  | n=3, waiting     |
  +------------------+

    factorial(2) called
      n=2, calls factorial(1), WAITS for result
      +------------------+
      | n=2, waiting     |
      +------------------+
      | n=3, waiting     |
      +------------------+

        factorial(1) called
          n=1, BASE CASE, returns 1
          +------------------+
          | n=1, returning 1|
          +------------------+
          | n=2, waiting    |
          +------------------+
          | n=3, waiting    |
          +------------------+

        factorial(1) returns 1
        factorial(2): 2 * 1 = 2, returns 2 (frame popped)
        factorial(2) returns 2
        factorial(3): 3 * 2 = 6, returns 6 (frame popped)
```

---

## 3. Recursion Tree — Visualizing Fibonacci

A recursion tree shows all the subcalls made during a recursive computation. It's the key tool for analyzing recursive algorithms.

### Fibonacci Recursion Tree for fib(4)

```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

The recursion tree for `fib(4)`:

```
                        fib(4)
                       /      \
                 fib(3)      fib(2)
                /     \       /    \
           fib(2)  fib(1)  fib(1)  fib(0)
           /    \
      fib(1)  fib(0)
         |       |
         1       0
```

### Computing the Tree (Bottom-Up)

```
Level 0:  fib(4)
Level 1:  fib(3) + fib(2)
Level 2:  (fib(2)+fib(1)) + (fib(1)+fib(0))
Level 3:  ((fib(1)+fib(0))+1) + (1+0)
Level 4:  ((1+0)+1) + (1+0)
         = 1 + 1 + 1 + 0
         = 3

Wait, let me recompute properly...

Actually the tree is:

                    fib(4)
                   /      \
              fib(3)      fib(2)
             /     \       /    \
         fib(2) fib(1) fib(1) fib(0)
         /    \
     fib(1) fib(0)
      |      |
      1      0

Counting leaves (base cases):
- fib(1) = 1
- fib(0) = 0
- fib(1) = 1
- fib(0) = 0
- fib(1) = 1

All fib(1) calls return 1, all fib(0) return 0.
Working back up:
fib(1) = 1
fib(0) = 0
fib(1) = 1
fib(0) = 0
fib(1) = 1

fib(2) = fib(1) + fib(0) = 1 + 0 = 1
fib(3) = fib(2) + fib(1) = 1 + 1 = 2
fib(4) = fib(3) + fib(2) = 2 + 1 = 3

Final result: fib(4) = 3
```

### The Critical Observation: Overlapping Subproblems

Look at the tree carefully:

- `fib(2)` is computed **twice** (once under `fib(3)`, once under `fib(4)`)
- `fib(1)` is computed **three times**

This redundancy is the core reason dynamic programming exists. Instead of recomputing subproblems, we cache results (memoization) or build solutions bottom-up (tabulation).

### The Exponential Problem

The number of nodes in the fib recursion tree grows exponentially:

- `fib(n)` makes approximately 2^n calls
- `fib(40)` ≈ 102,334,155 calls
- `fib(50)` ≈ 20,365,011,074 calls

This is why the naive recursive fibonacci is completely impractical for n > 40, but an iterative or memoized version runs in O(n).

---

## 4. Base Case — What Happens If You Miss It?

Forgetting the base case (or having a bug that prevents reaching it) causes **infinite recursion**, which manifests as a **stack overflow**.

### Python: RecursionError

```python
# Intentionally broken - no base case
def infinite_recursion(n):
    print(n)
    infinite_recursion(n + 1)  # Always progresses but never hits base case

try:
    infinite_recursion(1)
except RecursionError as e:
    print(f"RecursionError: {e}")
```

Output:
```
1
2
3
... (thousands of lines) ...
RecursionError: maximum recursion depth exceeded
```

Python's default recursion limit is 1000. You can see it:

```python
import sys
print(sys.getrecursionlimit())  # 1000
```

You can increase it (dangerous!), but it's almost never the right solution:

```python
import sys
sys.setrecursionlimit(10000)  # Don't do this casually
```

### The Stack Overflow in Practice

A stack overflow happens when the stack grows beyond its allocated memory. This is a serious error that crashes the program.

```python
# This will crash with RecursionError
def factorial(n):
    return n * factorial(n - 1)  # No base case!

factorial(1000)
# RecursionError: maximum recursion depth exceeded
```

### Go: Stack Overflow

Go handles it differently — the stack can grow dynamically. But you'll eventually run out of memory or hit the runtime's limit:

```go
package main

func infiniteRecursion(n int) int {
    return infiniteRecursion(n + 1) // missing base case
}

func main() {
    result := infiniteRecursion(1)
    println(result)
}
```

Running this in Go will eventually cause a stack overflow panic:

```
runtime: goroutine stack overflow
```

### Correct Version (With Base Case)

```python
def factorial(n):
    if n <= 1:          # Base case reached eventually
        return 1
    return n * factorial(n - 1)
```

---

## 5. Recursion vs Iteration

Both approaches can solve the same problems, but they suit different situations.

### When to Use Recursion

- **Problem is naturally recursive**: Tree traversals, file system navigation, JSON parsing
- **Divide and conquer**: Merge sort, quicksort, binary search
- **Backtracking**: Sudoku solver, N-queens, maze solving
- **Graph traversal**: DFS, topological sort
- **Recursive data structures**: Linked lists, trees, graphs

### When to Use Iteration

- **Explicit state management needed**: Loop counters, accumulators
- **Memory is constrained**: Each recursive call uses stack space
- **Performance matters**: Function call overhead is real
- **Simple linear problems**: Summing an array, finding max

### Comparing Solutions

**Recursive factorial:**
```python
def factorial(n):
    if n == 0:
        return 1
    return n * factorial(n - 1)
```

**Iterative factorial:**
```python
def factorial(n):
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result
```

**Recursive fibonacci (exponential time):**
```python
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)
```

**Iterative fibonacci (linear time):**
```python
def fib(n):
    if n <= 1:
        return n
    prev, curr = 0, 1
    for _ in range(2, n + 1):
        prev, curr = curr, prev + curr
    return curr
```

### Trade-offs Summary

| Aspect | Recursion | Iteration |
|--------|-----------|-----------|
| Readability | Often cleaner for recursive problems | Better for simple linear problems |
| Memory | Stack space per call (O(n) worst) | O(1) constant |
| Speed | Function call overhead | Faster, no call overhead |
| Debugging | Stack trace can be deep | Usually simpler |
| Tail call optimization | Can reduce memory (not in Python) | Always O(1) space |

---

## 6. Tail Recursion

Tail recursion occurs when the recursive call is the last operation in the function. The function returns the result of the recursive call directly, with no additional computation.

### Tail Recursive Function

```python
# NOT tail recursive - multiplication happens after the call returns
def factorial(n, accumulator=1):
    if n == 0:
        return accumulator
    return factorial(n - 1, n * accumulator)  # This is the LAST operation
    # After factorial returns, we don't do anything with the result
    # We just return it directly. This is tail recursion!
```

```python
# TAIL RECURSIVE
def factorial_tail(n, accumulator=1):
    if n == 0:
        return accumulator
    return factorial_tail(n - 1, n * accumulator)  # Last thing: return result of call

# NOT tail recursive - multiplication happens after recursive call returns
def factorial_not_tail(n):
    if n == 0:
        return 1
    return n * factorial_not_tail(n - 1)  # Last thing: multiply, not call
```

### The Tail Call Optimization (TCO) Opportunity

In a tail recursive function, the caller has finished all its work — it just returns what the callee returns. This means the callee's frame can **replace** the caller's frame, reusing the same stack space. This converts the recursion into what is effectively a loop.

### Python Does NOT Support TCO

Python intentionally does not implement tail call optimization. The Python philosophy prioritizes readability and explicit loops over hidden optimizations that can make stack traces confusing.

```python
import sys

# This will still cause stack overflow despite being tail recursive
def tail_factorial(n, acc=1):
    if n == 0:
        return acc
    return tail_factorial(n - 1, n * acc)

try:
    tail_factorial(10000)
except RecursionError:
    print("Still hits RecursionError - Python doesn't optimize tail calls")
```

### Go Does NOT Support TCO Either

Go also does not implement tail call optimization. The Go team explicitly considered it but decided against it, preferring explicit stack growth and clarity.

```go
package main

func tailFactorial(n int, acc int) int {
    if n == 0 {
        return acc
    }
    return tailFactorial(n-1, n*acc) // tail recursive but not optimized
}

func main() {
    result := tailFactorial(10000, 1)
    println(result)
}
```

This will also eventually cause a stack overflow for large enough inputs.

### Why It Still Matters

Even though Python and Go don't optimize tail calls, understanding tail recursion is important for:

1. **Reading algorithm analysis**: Many algorithm complexities are expressed in terms of "tail recursive with O(1) space" which implies effectively O(1) space when optimized.
2. **Functional programming**: Languages like Scheme, Haskell, and Scala implement TCO and you must write tail-recursive code to avoid stack overflow.
3. **Interview preparation**: Questions about tail recursion and optimization still appear.
4. **Designing your own recursion**: Knowing when you can optimize helps you design better solutions.

### Manually Converting Tail Recursion to Iteration

```python
# Tail recursive version
def tail_factorial(n, acc=1):
    if n == 0:
        return acc
    return tail_factorial(n - 1, n * acc)

# Equivalent iterative version
def factorial_iterative(n):
    acc = 1
    while n > 0:
        acc *= n
        n -= 1
    return acc
```

The iterative version has the same performance and never hits stack limits.

---

## 7. Recurrence Relations

A recurrence relation expresses the time complexity of a recursive algorithm in terms of the complexity of its subproblems. Solving recurrence relations is essential for analyzing recursive algorithms.

### How to Read Recurrence Relations

T(n) = ... describes the time to solve a problem of size n in terms of smaller problems.

### Common Patterns

#### Pattern 1: Linear Recurrence — T(n) = T(n-1) + O(1)

The problem shrinks by 1 each step. Example: recursive factorial.

```python
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)  # One smaller problem + O(1) work
```

Recurrence: T(n) = T(n-1) + O(1)

Solving:
```
T(n) = T(n-1) + 1
     = T(n-2) + 1 + 1
     = T(n-3) + 1 + 1 + 1
     ...
     = T(0) + n
     = O(n)
```

#### Pattern 2: Halving Recurrence — T(n) = T(n/2) + O(1)

The problem size halves each step. Example: binary search.

```python
def binary_search(arr, target, left, right):
    if left > right:              # base case: O(1)
        return -1
    mid = (left + right) // 2     # O(1)
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search(arr, target, mid + 1, right)  # T(n/2)
    else:
        return binary_search(arr, target, left, mid - 1)   # T(n/2)
```

Recurrence: T(n) = T(n/2) + O(1)

Solving (unrolled):
```
T(n) = T(n/2) + 1
     = T(n/4) + 1 + 1
     = T(n/8) + 1 + 1 + 1
     ...
     After k steps: T(n) = T(n/2^k) + k
     
When n/2^k = 1 → k = log2(n)
T(n) = T(1) + log(n)
     = O(log n)
```

#### Pattern 3: Divide and Conquer — T(n) = 2T(n/2) + O(1)

The problem splits into two equal halves. Example: merge sort's splitting phase (ignoring the merge work).

```python
def merge_sort(arr):
    if len(arr) <= 1:              # base case: O(1) check
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])   # T(n/2)
    right = merge_sort(arr[mid:])   # T(n/2)
    return merge(left, right)
```

Recurrence: T(n) = 2T(n/2) + O(1)

Solving (unrolled):
```
T(n) = 2T(n/2) + 1
     = 2(2T(n/4) + 1) + 1 = 4T(n/4) + 2 + 1
     = 4(2T(n/8) + 1) + 3 = 8T(n/8) + 4 + 2 + 1
     = 8T(n/8) + 7
     
After k splits: T(n) = 2^k * T(n/2^k) + (2^k - 1)
     
When n/2^k = 1 → k = log2(n) and 2^k = n
T(n) = n * T(1) + (n - 1)
     = n + n - 1
     = O(n)
```

### The Master Theorem

The Master Theorem provides a formula for recurrence relations of the form:

**T(n) = aT(n/b) + f(n)**

Where:
- a ≥ 1: number of subproblems
- n/b: size of each subproblem
- f(n): cost of dividing and combining

| Case | Condition | Result |
|------|-----------|--------|
| 1 | f(n) = O(n^log_b(a) - ε) | T(n) = Θ(n^log_b(a)) |
| 2 | f(n) = Θ(n^log_b(a)) | T(n) = Θ(n^log_b(a) * log n) |
| 3 | f(n) = Ω(n^log_b(a) + ε) | T(n) = Θ(f(n)) |

**Examples:**
- Merge sort: a=2, b=2, log_b(a)=1. f(n)=n^c where c=0. Case 2: Θ(n log n)
- Binary search: a=1, b=2, log_b(a)=0. f(n)=n^0=1. Case 2: Θ(log n)
- Binary tree traversal: a=2, b=2, but visiting nodes costs O(1): Θ(n)

---

## 8. Recursion in DSA Contexts

### Tree Traversal: Pre, In, Post-Order

Binary trees are naturally recursive structures — each node has left and right subtrees.

```python
class TreeNode:
    def __init__(self, val, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

#### Pre-Order: Visit node BEFORE children (root, left, right)

```python
def preorder(node):
    if node is None:
        return []
    result = [node.val]
    result.extend(preorder(node.left))
    result.extend(preorder(node.right))
    return result

# Or with side effects:
def preorder_visit(node, visited=None):
    if node is None:
        return
    if visited is None:
        visited = []
    visited.append(node.val)
    preorder_visit(node.left, visited)
    preorder_visit(node.right, visited)
    return visited
```

#### In-Order: Visit node BETWEEN children (left, root, right)

```python
def inorder(node):
    if node is None:
        return []
    result = []
    result.extend(inorder(node.left))
    result.append(node.val)
    result.extend(inorder(node.right))
    return result
# In-order traversal of BST gives sorted order!
```

#### Post-Order: Visit node AFTER children (left, right, root)

```python
def postorder(node):
    if node is None:
        return []
    result = []
    result.extend(postorder(node.left))
    result.extend(postorder(node.right))
    result.append(node.val)
    return result
# Used for: deleting trees, computing directory sizes
```

### Graph DFS (Depth-First Search)

```python
def dfs(graph, node, visited=None):
    if visited is None:
        visited = set()
    if node in visited:
        return
    visited.add(node)
    print(node)  # Process node
    for neighbor in graph[node]:
        dfs(graph, neighbor, visited)

# Using adjacency list
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B', 'F'],
    'F': ['C', 'E']
}

dfs(graph, 'A')
# Output: A B D E C F (order may vary based on dict iteration)
```

### Divide and Conquer: Merge Sort

```python
def merge_sort(arr):
    # Base case: 0 or 1 element arrays are sorted
    if len(arr) <= 1:
        return arr
    
    # Divide: split array in half
    mid = len(arr) // 2
    left = arr[:mid]
    right = arr[mid:]
    
    # Conquer: recursively sort each half
    left_sorted = merge_sort(left)
    right_sorted = merge_sort(right)
    
    # Combine: merge sorted halves
    return merge(left_sorted, right_sorted)

def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result

# Example
arr = [38, 27, 43, 3, 9, 82, 10]
sorted_arr = merge_sort(arr)
print(sorted_arr)  # [3, 9, 10, 27, 38, 43, 82]
```

### Backtracking: N-Queens

```python
def solve_n_queens(n):
    solutions = []
    
    def is_safe(board, row, col):
        # Check column (no need to check row - we're placing one per row)
        for i in range(row):
            if board[i] == col:
                return False
        # Check diagonal
        for i in range(row):
            if abs(board[i] - col) == abs(i - row):
                return False
        return True
    
    def backtrack(board, row):
        if row == n:
            # Found a valid solution
            solutions.append(board[:])
            return
        
        for col in range(n):
            if is_safe(board, row, col):
                board[row] = col          # Place queen
                backtrack(board, row + 1)  # Recurse to next row
                board[row] = -1           # Remove queen (backtrack)
    
    backtrack([-1] * n, 0)
    return solutions

# Find all solutions for 4 queens
solutions = solve_n_queens(4)
print(f"Found {len(solutions)} solutions for 4-queens")
# Visualize
for sol in solutions:
    for row in range(4):
        line = ['.' if col != sol[row] else 'Q' for col in range(4)]
        print(' '.join(line))
    print()
```

### Recursive Data Structure: Linked List

```python
class ListNode:
    def __init__(self, val, next=None):
        self.val = val
        self.next = next

def sum_list(node):
    if node is None:
        return 0
    return node.val + sum_list(node.next)

def reverse_list(node, prev=None):
    if node is None:
        return prev
    next_node = node.next
    node.next = prev
    return reverse_list(next_node, node)

def print_list(node):
    if node is None:
        print()
        return
    print(node.val, end=' -> ')
    print_list(node.next)

# Test
head = ListNode(1, ListNode(2, ListNode(3, ListNode(4))))
print("Sum:", sum_list(head))  # 10
print("Original: ", end='')
print_list(head)  # 1 -> 2 -> 3 -> 4 ->
reversed_head = reverse_list(head)
print("Reversed: ", end='')
print_list(reversed_head)  # 4 -> 3 -> 2 -> 1 ->
```

---

## 9. Debugging Recursion

Recursive bugs can be subtle. Here are proven techniques.

### Technique 1: Print the Call Stack

```python
def fib(n):
    import traceback
    print(f"fib({n}) called")
    # Print limited stack trace (last 3 frames)
    traceback.print_stack(limit=5)
    
    if n <= 1:
        return n
    result = fib(n - 1) + fib(n - 2)
    print(f"fib({n}) returning {result}")
    return result

fib(4)
```

### Technique 2: Use a Depth Parameter

```python
def fib(n, depth=0):
    indent = "  " * depth
    print(f"{indent}fib({n}) called at depth {depth}")
    
    if n <= 1:
        print(f"{indent}base case, returning {n}")
        return n
    
    result = fib(n - 1, depth + 1) + fib(n - 2, depth + 1)
    print(f"{indent}fib({n}) = {result}")
    return result

fib(4)
```

Output shows the tree structure:
```
fib(4) called at depth 0
  fib(3) called at depth 1
    fib(2) called at depth 2
      fib(1) called at depth 3
      base case, returning 1
      fib(0) called at depth 3
      base case, returning 0
    fib(2) = 1
    fib(1) called at depth 2
    base case, returning 1
  fib(3) = 2
  fib(2) called at depth 1
    fib(1) called at depth 2
    base case, returning 1
    fib(0) called at depth 2
    base case, returning 0
  fib(2) = 1
fib(4) = 3
```

### Technique 3: Visualize the Call Tree

```python
def visualize_fib(n, label="fib"):
    if n <= 1:
        return str(n)
    
    left = visualize_fib(n - 1, "L")
    right = visualize_fib(n - 2, "R")
    return f"({left} + {right})"

# For fib(4):
print(visualize_fib(4))
# Output: (((1 + 0) + 1) + (1 + 0))
# This is the expression tree showing the full computation
```

### Technique 4: Add Assertions

```python
def factorial(n):
    assert isinstance(n, int) and n >= 0, f"Invalid input: {n}"
    assert n <= 1000, "Recursion might be too deep, check your logic"
    
    if n <= 1:
        return 1
    return n * factorial(n - 1)
```

### Technique 5: Use Memoization to Isolate Bugs

```python
from functools import lru_cache

@lru_cache(maxsize=None)
def fib_memo(n):
    if n <= 1:
        return n
    return fib_memo(n - 1) + fib_memo(n - 2)

# With memoization, each value computed once
# If buggy, the cache makes it easier to trace
print(fib_memo(100))  # Works fast now
```

### Common Recursive Bugs

1. **Off-by-one in base case**: Using `n < 0` instead of `n <= 0` for factorial
2. **Wrong progress**: Decrementing by 2 instead of 1 when you meant to shrink by 1
3. **Missing return**: Forgetting to return the recursive call's result
4. **Mutating wrong variable**: Modifying the wrong variable in the recursive call
5. **Modifying global state**: Using shared mutable state that gets corrupted

---

## 10. DevOps Angle: Recursion in Infrastructure

Recursion isn't just for algorithms — DevOps and infrastructure have deep parallels.

### CI/CD: Stage Dependencies as Recursion

In a CI/CD pipeline, stages often depend on previous stages completing successfully. Resolving this dependency graph recursively is essential.

```yaml
# Example: GitLab CI pipeline
stages:
  - build
  - test
  - deploy

build_app:
  stage: build
  script:
    - docker build -t myapp:${CI_COMMIT_SHA} .

test_unit:
  stage: test
  needs: ["build_app"]           # Depends on build
  script:
    - docker run myapp:${CI_COMMIT_SHA} pytest

test_integration:
  stage: test
  needs: ["build_app"]           # Depends on build
  script:
    - docker run myapp:${CI_COMMIT_SHA} pytest -m integration

deploy_staging:
  stage: deploy
  needs: ["test_unit", "test_integration"]  # Depends on both tests
  script:
    - docker push myapp:${CI_COMMIT_SHA}
    - kubectl apply -f deployment-staging.yaml
```

**Dependency Resolution Algorithm (Recursive):**

```python
def resolve_dependencies(stage_name, resolved=None, in_progress=None):
    """
    Recursively resolve stage dependencies.
    Returns list of stages in execution order.
    """
    if resolved is None:
        resolved = set()
    if in_progress is None:
        in_progress = set()
    
    if stage_name in resolved:
        return []  # Already resolved
    
    if stage_name in in_progress:
        raise ValueError(f"Circular dependency detected: {stage_name}")
    
    in_progress.add(stage_name)
    
    # Get dependencies (would come from pipeline config)
    deps = get_dependencies(stage_name)
    
    # Recursively resolve each dependency
    for dep in deps:
        resolve_dependencies(dep, resolved, in_progress)
    
    in_progress.remove(stage_name)
    resolved.add(stage_name)
    
    return list(resolved)

# Example dependency graph
# deploy_prod depends on test_staging
# test_staging depends on build
# deploy_staging depends on test_staging

dependencies = {
    "build": [],
    "test_staging": ["build"],
    "test_unit": ["build"],
    "deploy_staging": ["test_staging"],
    "deploy_prod": ["test_staging"]  # Requires staging tests to pass
}

order = resolve_dependencies("deploy_prod")
print(f"Execution order: {order}")
# ['build', 'test_staging', 'deploy_staging'] (some stages omitted for clarity)
```

### Infrastructure as Code: Recursive Provisioning Order

When provisioning infrastructure, resources often have dependencies that must be created in order.

```python
# Terraform-style dependency resolution
infrastructure_graph = {
    "vpc": [],                          # No dependencies
    "subnet": ["vpc"],                  # Depends on VPC
    "security_group": ["vpc"],          # Depends on VPC
    "rds_instance": ["subnet", "security_group"],  # Depends on subnet and SG
    "ec2_instance": ["subnet", "security_group"],
    "load_balancer": ["ec2_instance", "rds_instance"],
    "dns_record": ["load_balancer"]
}

def provision(resource, provisioned=None):
    """
    Recursively provision resources in correct order.
    Returns True if provisioned successfully.
    """
    if provisioned is None:
        provisioned = set()
    
    if resource in provisioned:
        return True
    
    # Provision all dependencies first
    for dep in infrastructure_graph.get(resource, []):
        if dep not in provisioned:
            success = provision(dep, provisioned)
            if not success:
                return False
    
    # Now provision this resource
    print(f"Provisioning {resource}...")
    # ... actual provisioning logic here ...
    provisioned.add(resource)
    return True

# Provision everything needed for the load balancer
provision("load_balancer")
```

### Docker Build Layers: Recursive Dependency Resolution

Dockerfiles build from base images upward. Each layer depends on the previous one, and building requires resolving these dependencies.

```dockerfile
# Layer 1: Base
FROM python:3.11-slim

# Layer 2: Dependencies (depends on Layer 1)
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Layer 3: Application code (depends on Layer 2)
COPY . .

# Layer 4: Entry point (depends on Layer 3)
CMD ["python", "main.py"]
```

```python
# Analyzing Docker layer build order
layers = {
    "base": [],
    "dependencies": ["base"],
    "application": ["dependencies"],
    "entrypoint": ["application"]
}

def build_layers(target_layer, built=None):
    """
    Recursively determine build order for Docker layers.
    """
    if built is None:
        built = set()
    
    if target_layer in built:
        return []
    
    # Build all dependencies first
    for dep in layers.get(target_layer, []):
        if dep not in built:
            build_layers(dep, built)
    
    print(f"Building layer: {target_layer}")
    built.add(target_layer)
    return list(built)

# Build starting from application layer
build_layers("application")
# Output:
#   Building layer: base
#   Building layer: dependencies
#   Building layer: application
```

### Kubernetes: Recursive Resource Dependencies

```python
# Kubernetes resource creation order
kubernetes_resources = {
    "namespace": [],
    "configmap": ["namespace"],
    "secret": ["namespace"],
    "service_account": ["namespace"],
    "role": ["namespace"],
    "role_binding": ["namespace", "role", "service_account"],
    "deployment": ["namespace", "configmap", "secret", "service_account"],
    "service": ["namespace", "deployment"],
    "ingress": ["namespace", "service"],
}

def create_k8s_resource(resource_name, created=None):
    """Recursively create K8s resources in correct order."""
    if created is None:
        created = set()
    
    if resource_name in created:
        return True
    
    # Create all dependencies first
    for dep in kubernetes_resources.get(resource_name, []):
        if dep not in created:
            create_k8s_resource(dep, created)
    
    print(f"Creating Kubernetes resource: {resource_name}")
    created.add(resource_name)
    return True

# Create the full stack needed for an application
create_k8s_resource("ingress")
```

---

## 11. Exercises

### Exercise 1: Recursive Factorial with Call Stack Trace

```python
def factorial_with_trace(n, indent=0):
    """Compute factorial(n) with detailed call tracing."""
    prefix = "  " * indent
    
    # Show entering the function
    print(f"{prefix}factorial({n}) called")
    
    # Base case
    if n <= 1:
        print(f"{prefix}  base case: returning 1")
        return 1
    
    # Recursive case - show what we're about to compute
    print(f"{prefix}  computing {n} * factorial({n - 1})")
    
    result = n * factorial_with_trace(n - 1, indent + 1)
    
    print(f"{prefix}  returning {result}")
    return result

print("Factorial of 5:")
result = factorial_with_trace(5)
print(f"\nFinal result: {result}")

# Output:
# factorial(5) called
#   computing 5 * factorial(4)
#   factorial(4) called
#     computing 4 * factorial(3)
#     factorial(3) called
#       computing 3 * factorial(2)
#       factorial(2) called
#         computing 2 * factorial(1)
#         factorial(1) called
#           base case: returning 1
#         returning 2
#       returning 6
#     returning 24
#   returning 120
#
# Final result: 120
```

### Exercise 2: Fibonacci — Showing the Exponential Blowup

```python
import sys

# Track number of calls
call_count = 0

def fib_counted(n):
    """Fibonacci with call counting."""
    global call_count
    call_count += 1
    
    if n <= 1:
        return n
    
    return fib_counted(n - 1) + fib_counted(n - 2)

# Measure calls for different values of n
print("Fibonacci call count analysis:")
print("-" * 50)
print(f"{'n':>4} | {'Calls':>12} | {'Result':>8}")
print("-" * 50)

for n in range(0, 16):
    call_count = 0
    result = fib_counted(n)
    print(f"{n:>4} | {call_count:>12} | {result:>8}")

print("-" * 50)
print("\nNotice: call count grows exponentially!")
print("Each increment of n roughly doubles the work.")
print(f"fib(15) = {fib_counted(15)} (but with {call_count} calls)")
```

Output demonstrates the exponential growth:

```
Fibonacci call count analysis:
------------------------------------------------
   n |        Calls |   Result
------------------------------------------------
   0 |           1 |        0
   1 |           1 |        1
   2 |           3 |        1
   3 |           5 |        2
   4 |           9 |        3
   5 |          15 |        5
   6 |          25 |        8
   7 |          41 |       13
   8 |          67 |       21
   9 |         109 |       34
  10 |         177 |       55
  11 |         287 |       89
  12 |         465 |      144
  13 |         753 |      233
  14 |        1219 |      377
  15 |        1973 |      610
------------------------------------------------

Notice: call count grows exponentially!
Each increment of n roughly doubles the work.
fib(15) = 610 (but with 1973 calls)
```

### Exercise 3: Count Files in Directory Tree Recursively

```python
import os

def count_files_recursive(directory):
    """
    Count all files in a directory tree recursively.
    Uses os.walk pattern but implemented recursively for practice.
    """
    count = 0
    
    try:
        entries = os.listdir(directory)
    except PermissionError:
        print(f"Permission denied: {directory}")
        return 0
    
    for entry in entries:
        path = os.path.join(directory, entry)
        
        if os.path.isfile(path):
            count += 1
        elif os.path.isdir(path):
            # Recurse into subdirectory
            count += count_files_recursive(path)
    
    return count

def count_files_with_depth(directory, max_depth=None, current_depth=0, indent=0):
    """
    Count files showing the directory structure with depth tracking.
    """
    count = 0
    prefix = "  " * indent
    
    try:
        entries = sorted(os.listdir(directory))
    except PermissionError:
        print(f"{prefix}[Permission denied]")
        return 0
    
    for entry in entries:
        path = os.path.join(directory, entry)
        
        if os.path.isfile(path):
            count += 1
            print(f"{prefix}{entry} (file)")
        elif os.path.isdir(path):
            print(f"{prefix}{entry}/ (dir)")
            
            if max_depth is None or current_depth < max_depth:
                count += count_files_with_depth(
                    path, 
                    max_depth, 
                    current_depth + 1, 
                    indent + 1
                )
    
    return count

# Example usage
if __name__ == "__main__":
    # Count files in current directory
    print("File count in current directory:")
    count = count_files_recursive(".")
    print(f"Total files: {count}")
    
    print("\n" + "=" * 50)
    print("Detailed view (max depth 2):")
    print("=" * 50)
    count = count_files_with_depth(".", max_depth=2)
    print("=" * 50)
    print(f"Total files: {count}")
```

### Exercise 4: Implement Merge Sort Recursively

```python
def merge_sort(arr):
    """
    Sort an array using divide and conquer.
    
    Algorithm:
    1. Base case: arrays of length 0 or 1 are already sorted
    2. Divide: split array into two halves
    3. Conquer: recursively sort each half
    4. Combine: merge the two sorted halves
    
    Time complexity: O(n log n) in all cases
    Space complexity: O(n) for the merge operation
    """
    # Base case: 0 or 1 element arrays are sorted
    if len(arr) <= 1:
        return arr
    
    # Divide: find midpoint
    mid = len(arr) // 2
    
    # Conquer: recursively sort each half
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    # Combine: merge sorted halves
    return merge(left, right)


def merge(left, right):
    """
    Merge two sorted arrays into one sorted array.
    
    This is the key operation that makes merge sort efficient.
    Instead of comparing every pair (O(n²)), we merge in O(n).
    """
    result = []
    i = j = 0
    
    # Compare elements from both arrays in order
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    
    # Append any remaining elements (one array is exhausted)
    # Only one of these will have elements
    result.extend(left[i:])
    result.extend(right[j:])
    
    return result


def merge_sort_inplace(arr, low=None, high=None):
    """
    In-place merge sort (more memory efficient).
    Uses indices to work on subarrays without creating new copies.
    """
    if low is None:
        low = 0
    if high is None:
        high = len(arr)
    
    # Base case: subarray of length 1
    if high - low <= 1:
        return arr
    
    mid = (low + high) // 2
    
    # Recursively sort each half
    merge_sort_inplace(arr, low, mid)
    merge_sort_inplace(arr, mid, high)
    
    # Merge the sorted halves in place
    merge_inplace(arr, low, mid, high)
    
    return arr


def merge_inplace(arr, low, mid, high):
    """
    Merge two sorted subarrays in place.
    arr[low:mid] and arr[mid:high] are sorted.
    """
    left = arr[low:mid]
    right = arr[mid:high]
    
    i = j = 0
    k = low
    
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            arr[k] = left[i]
            i += 1
        else:
            arr[k] = right[j]
            j += 1
        k += 1
    
    # Copy remaining elements
    while i < len(left):
        arr[k] = left[i]
        i += 1
        k += 1
    
    while j < len(right):
        arr[k] = right[j]
        j += 1
        k += 1


# Test the algorithms
if __name__ == "__main__":
    # Test data
    arrays = [
        [64, 34, 25, 12, 22, 11, 90],
        [38, 27, 43, 3, 9, 82, 10],
        [5, 2, 8, 1, 9, 3, 7, 4, 6],
        [1],
        [],
        [3, 3, 3, 1, 1, 2, 2]
    ]
    
    for arr in arrays:
        print(f"Original: {arr}")
        
        # Create copies for each algorithm
        result1 = merge_sort(arr[:])
        print(f"Sorted:   {result1}")
        
        result2 = merge_sort_inplace(arr[:])
        print(f"In-place: {result2}")
        print()
    
    # Performance demonstration
    import time
    import random
    
    print("Performance test on 10,000 elements:")
    large_array = [random.randint(0, 10000) for _ in range(10000)]
    
    test_array = large_array[:]
    start = time.time()
    merge_sort(test_array)
    elapsed = time.time() - start
    print(f"  merge_sort: {elapsed:.4f}s")
    
    test_array = large_array[:]
    start = time.time()
    merge_sort_inplace(test_array)
    elapsed = time.time() - start
    print(f"  merge_sort_inplace: {elapsed:.4f}s")
```

---

## Key Takeaways

1. **Every recursive function needs a base case** that eventually stops the recursion. Without it, you get infinite recursion (stack overflow).

2. **The call stack tracks all active function calls.** Each recursive call adds a frame; each return pops a frame. Stack depth = recursion depth.

3. **Overlapping subproblems are the reason to learn dynamic programming.** Fibonacci has many repeated computations — memoization fixes this.

4. **Tail recursion is an optimization opportunity**, but Python and Go don't implement it. Design recursive functions knowing they won't be optimized.

5. **Recurrence relations let you analyze recursive algorithm complexity.** T(n) = T(n/2) + O(1) = O(log n) is the binary search pattern.

6. **Recursion appears everywhere in DevOps**: dependency resolution in CI/CD, infrastructure provisioning order, Docker layer builds.

7. **When debugging recursion**, use depth parameters and print statements to see the call tree structure.

---

## Further Reading

- "Introduction to Algorithms" (CLRS) — Chapter 4 covers recursion and divide-and-conquer
- "Structure and Interpretation of Computer Programs" (SICP) — classic text on recursive thinking
- Python documentation on recursion limits: `sys.getrecursionlimit()`
- Go blog on tail calls: golang.org/blog/safari

---

*Next up: [Time Complexity Analysis](../stage2/big-o-notation.md) — analyzing algorithm efficiency systematically.*