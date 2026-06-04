# Stage 2 — Stacks and Queues

**Module:** stage2/stack-queue.md  
**Goal:** Implement and apply stacks and queues — DFS, BFS, expression evaluation, and the LRU cache.  
**Prerequisites:** Stage 1 (Big-O), Python 101.4 (data structures).

---

## 1. Stack — LIFO

Last In, First Out. Think of a stack of plates — you add to the top, remove from the top.

```
push(1)  push(2)  push(3)  pop() → 3
                          [3]
                      [2]
                      [1]
```

| Operation | Complexity |
|-----------|-----------|
| `push(x)` | **O(1)** |
| `pop()` | **O(1)** |
| `peek()` | **O(1)** |
| `is_empty()` | **O(1)** |

### Python Implementation

```python
class Stack:
    """Stack using Python list — O(1) for push/pop/peek."""
    def __init__(self):
        self._items = []

    def push(self, item) -> None:
        self._items.append(item)

    def pop(self):
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._items.pop()

    def peek(self):
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._items[-1]

    def is_empty(self) -> bool:
        return len(self._items) == 0

    def __len__(self) -> int:
        return len(self._items)

    def __repr__(self) -> str:
        return f"Stack({self._items!r})"


# Demo
s = Stack()
s.push(1)
s.push(2)
s.push(3)
print(s)          # Stack([1, 2, 3])
print(s.peek())   # 3
print(s.pop())    # 3
print(s.pop())    # 2
print(s.is_empty())  # False
print(s.pop())    # 1
print(s.is_empty())  # True
```

### Go Implementation

```go
package main

import "errors"

type Stack struct {
    items []int
}

func (s *Stack) Push(x int) {
    s.items = append(s.items, x)
}

func (s *Stack) Pop() (int, error) {
    if s.IsEmpty() {
        return 0, errors.New("pop from empty stack")
    }
    top := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return top, nil
}

func (s *Stack) Peek() (int, error) {
    if s.IsEmpty() {
        return 0, errors.New("peek from empty stack")
    }
    return s.items[len(s.items)-1], nil
}

func (s *Stack) IsEmpty() bool {
    return len(s.items) == 0
}

func (s *Stack) Len() int {
    return len(s.items)
}
```

---

## 2. Queue — FIFO

First In, First Out. Think of a line at a coffee shop.

```
enqueue(1)  enqueue(2)  dequeue() → 1
  [1]
  [2]  [1]
```

| Operation | List (append/pop(0)) | collections.deque |
|-----------|----------------------|-------------------|
| `enqueue(x)` | O(1) | **O(1)** |
| `dequeue()` | O(n) — shifts all | **O(1)** |

**Key insight:** Python list is terrible for queue operations — `pop(0)` is O(n). Use `collections.deque` for O(1) at both ends.

### Python — Using deque

```python
from collections import deque

class Queue:
    """Queue using collections.deque — O(1) at both ends."""
    def __init__(self):
        self._items = deque()

    def enqueue(self, item) -> None:
        self._items.append(item)      # add to right (tail)

    def dequeue(self):
        if self.is_empty():
            raise IndexError("dequeue from empty queue")
        return self._items.popleft()  # remove from left (head)

    def peek(self):
        if self.is_empty():
            raise IndexError("peek from empty queue")
        return self._items[0]

    def is_empty(self) -> bool:
        return len(self._items) == 0

    def __len__(self) -> int:
        return len(self._items)

    def __repr__(self) -> str:
        return f"Queue({list(self._items)!r})"
```

### Python — Deque as Sliding Window

```python
from collections import deque

def moving_average(data: list[float], window: int) -> list[float]:
    """
    Calculate moving average using deque as fixed-size sliding window.
    O(n) time, O(window) space.
    """
    result = []
    dq = deque()  # stores (index, value) pairs

    for i, val in enumerate(data):
        # Remove items that fell out of window
        while dq and dq[0][0] <= i - window:
            dq.popleft()

        dq.append((i, val))

        # Calculate average once window is full
        if i >= window - 1:
            avg = sum(v for _, v in dq) / window
            result.append(avg)

    return result

prices = [100.0, 101.0, 102.0, 101.0, 99.0, 100.0, 103.0]
print(moving_average(prices, 3))
# [101.0, 101.33, 101.0, 100.0, 100.67]
```

### Go — Channel as Queue

```go
package main

import "fmt"

func main() {
    // Buffered channel = simple queue
    queue := make(chan int, 10)

    // Enqueue
    queue <- 1
    queue <- 2
    queue <- 3

    // Dequeue
    fmt.Println(<-queue) // 1
    fmt.Println(<-queue) // 2
}
```

---

## 3. Stack Applications

### 3A — Balanced Parentheses

```python
def is_balanced(s: str) -> bool:
    """
    Check if brackets are properly balanced: (), [], {}
    O(n) time, O(n) space.
    """
    stack = []
    matching = {')': '(', ']': '[', '}': '{'}

    for char in s:
        if char in '([{':
            stack.append(char)
        elif char in ')]}':
            if not stack or stack[-1] != matching[char]:
                return False
            stack.pop()

    return len(stack) == 0

# Tests
assert is_balanced("()") == True
assert is_balanced("()[]{}") == True
assert is_balanced("(]") == False
assert is_balanced("([)]") == False
assert is_balanced("{[]}") == True
assert is_balanced("") == True  # empty is balanced
assert is_balanced("((())") == False  # unclosed
```

### 3B — Infix to Postfix (Reverse Polish Notation)

```python
def infix_to_postfix(expr: str) -> str:
    """
    Convert infix expression to postfix.
    2 + 3 * 4  →  2 3 4 *
    (2 + 3) * 4  →  2 3 + 4 *

    Operator precedence: (lowest) + -  * / (highest)
    """
    precedence = {'+': 1, '-': 1, '*': 2, '/': 2}
    stack = []
    output = []

    for token in expr.split():
        if token.isdigit():
            output.append(token)
        elif token in '+-*/':
            while (stack and stack[-1] != '(' and
                   precedence.get(stack[-1], 0) >= precedence[token]):
                output.append(stack.pop())
            stack.append(token)
        elif token == '(':
            stack.append(token)
        elif token == ')':
            while stack and stack[-1] != '(':
                output.append(stack.pop())
            stack.pop()  # remove '('

    while stack:
        output.append(stack.pop())

    return " ".join(output)

# Tests
assert infix_to_postfix("2 + 3") == "2 3 +"
assert infix_to_postfix("2 + 3 * 4") == "2 3 4 * +"
assert infix_to_postfix("( 2 + 3 ) * 4") == "2 3 + 4 *"
assert infix_to_postfix("( 1 + 2 ) * ( 3 - 4 ) / ( 5 + 6 )") == "1 2 + 3 4 - * 5 6 + /"
```

### 3C — Evaluate Postfix

```python
def evaluate_postfix(expr: str) -> int:
    """
    Evaluate a postfix expression.
    2 3 4 * +  =  2 + (3 * 4) = 14
    O(n) time, O(n) space.
    """
    stack = []
    ops = {'+': lambda a, b: a + b,
           '-': lambda a, b: a - b,
           '*': lambda a, b: a * b,
           '/': lambda a, b: int(a / b)}

    for token in expr.split():
        if token.isdigit() or (token.startswith('-') and token[1:].isdigit()):
            stack.append(int(token))
        elif token in ops:
            b = stack.pop()
            a = stack.pop()
            stack.append(ops[token](a, b))

    return stack[0]

assert evaluate_postfix("2 3 4 * +") == 14
assert evaluate_postfix("5 1 2 + 4 * + 3 -") == 14  # 5 + ((1+2)*4) - 3
```

---

## 4. Queue Applications

### 4A — BFS (Breadth-First Search)

```python
from collections import deque

def bfs(graph: dict[str, list[str]], start: str) -> list[str]:
    """
    BFS traversal of a graph.
    O(V + E) time, O(V) space.
    Returns nodes in breadth-first order.
    """
    visited = set([start])
    queue = deque([start])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return order

# Graph: adjacency list
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B', 'F'],
    'F': ['C', 'E'],
}

print(bfs(graph, 'A'))  # ['A', 'B', 'C', 'D', 'E', 'F']
```

### 4B — BFS Shortest Path

```python
from collections import deque

def bfs_shortest_path(graph: dict[str, list[str]], start: str, end: str) -> list[str] | None:
    """
    Find shortest path from start to end in unweighted graph.
    Returns path as list of nodes, or None if no path exists.
    """
    if start == end:
        return [start]

    visited = {start}
    queue = deque([(start, [start])])  # (node, path)

    while queue:
        node, path = queue.popleft()

        for neighbor in graph[node]:
            if neighbor == end:
                return path + [neighbor]
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))

    return None

# Same graph as above
print(bfs_shortest_path(graph, 'A', 'F'))  # ['A', 'C', 'F'] or ['A', 'B', 'E', 'F']
```

---

## 5. Deque — LRU Cache

LRU (Least Recently Used) cache using `OrderedDict` (or `collections.deque`):

```python
from collections import OrderedDict

class LRUCache:
    """
    O(1) get and O(1) put using OrderedDict.
    OrderedDict maintains insertion order; move_to_end() updates "recency".
    """
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = OrderedDict()

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)   # mark as most recently used
        return self.cache[key]

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)  # evict LRU (oldest = first)


# Test
cache = LRUCache(2)
cache.put(1, 1)
cache.put(2, 2)
print(cache.get(1))    # 1 — key 1 was accessed
cache.put(3, 3)        # evicts key 2 (LRU)
print(cache.get(2))    # -1 (not found)
print(cache.get(3))    # 3
cache.put(4, 4)        # evicts key 1 (LRU — was accessed but still older than 3)
print(cache.get(1))    # -1
print(cache.get(3))    # 3
print(cache.get(4))    # 4
```

### Go — LRU Cache with Doubly Linked List + HashMap

```go
package main

import "fmt"

type DNode struct {
    Key  int
    Val  int
    Prev *DNode
    Next *DNode
}

type LRUCache struct {
    capacity int
    cache    map[int]*DNode
    head     *DNode  // dummy head (LRU end)
    tail     *DNode  // dummy tail (MRU end)
}

func NewLRU(cap int) *LRUCache {
    head := &DNode{}
    tail := &DNode{}
    head.Next = tail
    tail.Prev = head
    return &LRUCache{
        capacity: cap,
        cache:    make(map[int]*DNode),
        head:     head,
        tail:     tail,
    }
}

func (l *LRUCache) Get(key int) int {
    node, ok := l.cache[key]
    if !ok {
        return -1
    }
    l.moveToFront(node)
    return node.Val
}

func (l *LRUCache) Put(key, val int) {
    if node, ok := l.cache[key]; ok {
        node.Val = val
        l.moveToFront(node)
        return
    }
    node := &DNode{Key: key, Val: val}
    l.cache[key] = node
    l.addToFront(node)
    if len(l.cache) > l.capacity {
        l.removeLRU()
    }
}

func (l *LRUCache) addToFront(node *DNode) {
    node.Prev = l.head
    node.Next = l.head.Next
    l.head.Next.Prev = node
    l.head.Next = node
}

func (l *LRUCache) removeNode(node *DNode) {
    node.Prev.Next = node.Next
    node.Next.Prev = node.Prev
}

func (l *LRUCache) moveToFront(node *DNode) {
    l.removeNode(node)
    l.addToFront(node)
}

func (l *LRUCache) removeLRU() {
    lru := l.tail.Prev
    l.removeNode(lru)
    delete(l.cache, lru.Key)
}

func main() {
    cache := NewLRU(2)
    cache.Put(1, 1)
    cache.Put(2, 2)
    fmt.Println(cache.Get(1)) // 1
    cache.Put(3, 3)            // evicts 2
    fmt.Println(cache.Get(2))  // -1
    cache.Put(4, 4)            // evicts 1
    fmt.Println(cache.Get(1))  // -1
    fmt.Println(cache.Get(3))  // 3
    fmt.Println(cache.Get(4))  // 4
}
```

---

## 6. DevOps Angle

| Use Case | Structure | Why |
|----------|-----------|-----|
| **Function call stack** | Stack | Tracebacks show call order |
| **CI/CD stage ordering** | Stack | Reverse dependency order for cleanup |
| **Message queue (SQS)** | Queue | FIFO ordering for job processing |
| **Kubernetes shutdown** | Stack | Graceful termination: reverse order of start |
| **Log aggregation window** | Deque | Rolling window over last N log entries |
| **Rate limiting** | Queue | Token bucket, requests queued by arrival |
| **Service mesh routing** | Stack | Middleware pipeline (push/pop handlers) |

---

## 7. Exercises

### Exercise 1: Balanced Parentheses

```python
assert is_balanced("()") == True
assert is_balanced("()[]{}") == True
assert is_balanced("(]") == False
assert is_balanced("{[]}") == True
assert is_balanced("((())") == False
```

### Exercise 2: Implement BFS

```python
# Given the graph above, verify:
# bfs(graph, 'A') returns nodes in BFS order starting from 'A'
# bfs_shortest_path(graph, 'A', 'F') returns shortest path
```

### Exercise 3: Min Stack

```python
class MinStack:
    """
    Stack that supports push, pop, top, and getMin in O(1).
    Hint: use two stacks — one for values, one for running minimums.
    """
    def __init__(self):
        pass

    def push(self, val: int) -> None:
        pass

    def pop(self) -> None:
        pass

    def top(self) -> int:
        pass

    def getMin(self) -> int:
        pass

# Test
ms = MinStack()
ms.push(3); ms.push(5); ms.push(1); ms.push(2)
assert ms.getMin() == 1
ms.pop()
assert ms.top() == 1
assert ms.getMin() == 1
ms.pop()
assert ms.getMin() == 3
```

### Exercise 4: Stack-Based Calculator

```python
def evaluate(expr: str) -> int:
    """
    Evaluate a simple expression with + and * only.
    Tokens are space-separated integers or operators.
    Uses a stack.
    
    "2 3 +" → 5
    "2 3 4 + *" → 2 * (3 + 4) = 14
    """
    pass
```

### Exercise 5: Go — BFS Shortest Path

```go
func bfsShortestPath(graph map[string][]string, start, end string) []string {
    // Return shortest path from start to end
    // or nil if no path exists
}
```
