# Stage 2 — Linked Lists

**Module:** stage2/linkedlist.md  
**Goal:** Implement linked lists from scratch, understand tradeoffs vs arrays, apply two-pointer techniques.  
**Prerequisites:** Stage 1 (Big-O), Python 101.5 (OOP/dataclasses).

---

## 1. What Is a Linked List?

A linked list is a chain of **nodes**. Each node holds a value and a pointer to the next node. No contiguity in memory — nodes can be scattered across the heap.

```
Array (contiguous):
[  10  ][  20  ][  30  ][  40  ]
  0x100   0x104   0x108   0x10C

Linked List (scattered):
Node(10) -> Node(20) -> Node(30) -> None
 0x200     0x3A0     0x150
```

**vs Array:**
- Array: O(1) random access, O(n) insert/delete at arbitrary positions
- Linked list: O(n) random access, O(1) insert/delete at known position (head or after a given node)

---

## 2. Types of Linked Lists

| Type | Description | Use Case |
|------|-------------|----------|
| **Singly** | Each node has `next` pointer only | Simple queue, stack |
| **Doubly** | Each node has `next` AND `prev` pointer | LRU cache, text editor (undo/redo) |
| **Circular** | Last node points back to first | Round-robin scheduling, circular buffers |

---

## 3. Cost Model

| Operation | Singly (head) | Doubly |
|-----------|--------------|--------|
| Access at index i | O(n) | O(n) |
| Insert at head | **O(1)** | **O(1)** |
| Insert at tail | O(n) (no tail ptr) / **O(1)** (with tail ptr) | O(n) / O(1) |
| Delete at head | **O(1)** | **O(1)** |
| Delete after node | **O(1)** (just relink) | **O(1)** |
| Search | O(n) | O(n) |

**Key insight:** Insert/delete at a known position is O(1). Searching for that position is O(n). Net cost is usually O(n) unless you're already at the right position.

---

## 4. Python — Singly Linked List with Dataclass

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class ListNode:
    """A singly linked list node."""
    val: int
    next: Optional['ListNode'] = None

class SinglyLinkedList:
    """Singly linked list with head pointer."""
    def __init__(self):
        self.head: Optional[ListNode] = None
        self.size = 0

    def append(self, val: int) -> None:
        """Add to tail. O(n)."""
        new_node = ListNode(val)
        if not self.head:
            self.head = new_node
        else:
            curr = self.head
            while curr.next:
                curr = curr.next
            curr.next = new_node
        self.size += 1

    def prepend(self, val: int) -> None:
        """Add to head. O(1)."""
        new_node = ListNode(val, self.head)
        self.head = new_node
        self.size += 1

    def delete(self, val: int) -> bool:
        """Delete first occurrence of val. O(n)."""
        if not self.head:
            return False
        if self.head.val == val:
            self.head = self.head.next
            self.size -= 1
            return True
        curr = self.head
        while curr.next:
            if curr.next.val == val:
                curr.next = curr.next.next
                self.size -= 1
                return True
            curr = curr.next
        return False

    def find(self, val: int) -> bool:
        """O(n)."""
        curr = self.head
        while curr:
            if curr.val == val:
                return True
            curr = curr.next
        return False

    def __len__(self) -> int:
        return self.size

    def __repr__(self) -> str:
        vals = []
        curr = self.head
        while curr:
            vals.append(str(curr.val))
            curr = curr.next
        return " -> ".join(vals) + " -> None"

    def to_list(self) -> list[int]:
        """Convert to Python list for easy comparison."""
        result = []
        curr = self.head
        while curr:
            result.append(curr.val)
            curr = curr.next
        return result


# Demo
ll = SinglyLinkedList()
for v in [1, 2, 3, 4, 5]:
    ll.append(v)
print(ll)                  # 1 -> 2 -> 3 -> 4 -> 5 -> None
ll.prepend(0)
print(ll)                  # 0 -> 1 -> 2 -> 3 -> 4 -> 5 -> None
ll.delete(3)
print(ll)                  # 0 -> 1 -> 2 -> 4 -> 5 -> None
print(ll.find(4))          # True
print(len(ll))             # 6
```

---

## 5. Python — Doubly Linked List

```python
@dataclass
class DListNode:
    """A doubly linked list node."""
    val: int
    prev: Optional['DListNode'] = None
    next: Optional['DListNode'] = None

class DoublyLinkedList:
    """Doubly linked list with head and tail pointers."""
    def __init__(self):
        self.head: Optional[DListNode] = None
        self.tail: Optional[DListNode] = None
        self.size = 0

    def append(self, val: int) -> None:
        """Add to tail. O(1) with tail pointer."""
        new_node = DListNode(val)
        if not self.tail:
            self.head = self.tail = new_node
        else:
            new_node.prev = self.tail
            self.tail.next = new_node
            self.tail = new_node
        self.size += 1

    def prepend(self, val: int) -> None:
        """Add to head. O(1)."""
        new_node = DListNode(val)
        if not self.head:
            self.head = self.tail = new_node
        else:
            new_node.next = self.head
            self.head.prev = new_node
            self.head = new_node
        self.size += 1

    def delete(self, node: DListNode) -> None:
        """Delete a node given a reference. O(1)."""
        if node.prev:
            node.prev.next = node.next
        else:
            self.head = node.next
        if node.next:
            node.next.prev = node.prev
        else:
            self.tail = node.prev
        self.size -= 1

    def __repr__(self) -> str:
        vals = []
        curr = self.head
        while curr:
            vals.append(str(curr.val))
            curr = curr.next
        return " <-> ".join(vals) + " <-> None"

    def reverse(self) -> None:
        """Reverse in-place by swapping prev/next for all nodes."""
        curr = self.head
        self.head, self.tail = self.tail, self.head
        while curr:
            curr.prev, curr.next = curr.next, curr.prev
            curr = curr.prev
```

---

## 6. Floyd's Cycle Detection (Tortoise and Hare)

If a linked list has a cycle, how do you detect it?

**Algorithm:**  
- Slow pointer moves 1 step at a time  
- Fast pointer moves 2 steps at a time  
- If there's a cycle, fast will eventually lap slow → they meet  

**Why O(1) space?** No extra data structures — just two pointers.

```python
def has_cycle(head: Optional[ListNode]) -> bool:
    """
    Floyd's algorithm. O(n) time, O(1) space.
    """
    if not head or not head.next:
        return False

    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next           # move 1 step
        fast = fast.next.next      # move 2 steps
        if slow is fast:           # they met
            return True

    return False
```

**Finding the cycle start:** Once slow and fast meet, reset slow to head and move both one step at a time. Where they meet again is the cycle start.

```python
def detect_cycle_start(head: Optional[ListNode]) -> Optional[ListNode]:
    """Find where the cycle begins."""
    if not head:
        return None

    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            break

    if not fast or not fast.next:
        return None  # no cycle

    # Reset slow to head, move both 1 step until they meet
    slow = head
    while slow is not fast:
        slow = slow.next
        fast = fast.next

    return slow  # cycle start node
```

---

## 7. Reversing a Linked List

### Iterative Reversal

```python
def reverse_linked_list(head: Optional[ListNode]) -> Optional[ListNode]:
    """
    Reverse a singly linked list iteratively.
    O(n) time, O(1) space.
    
    prev -> curr -> next_node
    After: prev <- curr   (next_node advances)
    """
    prev = None
    curr = head
    while curr:
        next_node = curr.next   # save next
        curr.next = prev        # reverse pointer
        prev = curr             # advance prev
        curr = next_node        # advance curr
    return prev  # prev is now the new head

# Trace:
# Initial: None <- 1    2 -> 3 -> None
#                 prev  curr
#
# After step 1: None <- 1 <- 2    3 -> None
#                      prev  curr
#
# After step 2: None <- 1 <- 2 <- 3
#                           prev  curr (None)
# Return prev = 3
```

### Recursive Reversal

```python
def reverse_recursive(head: Optional[ListNode]) -> Optional[ListNode]:
    """
    Reverse recursively.
    Base case: empty or single node.
    Recursive case: reverse the rest, then append head to the tail.
    """
    if not head or not head.next:
        return head

    new_head = reverse_recursive(head.next)  # reverse tail
    head.next.next = head   # make next node point back to current
    head.next = None        # remove old forward pointer
    return new_head
```

### Finding the Middle

Use slow/fast pointers. When fast reaches the end, slow is at the middle.

```python
def find_middle(head: Optional[ListNode]) -> Optional[ListNode]:
    """Return the middle node. If even-length, returns second middle."""
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow

# Odd length [1,2,3,4,5]: slow ends at 3
# Even length [1,2,3,4]:   slow ends at 3 (second of two)
```

---

## 8. Go — Singly Linked List

```go
package main

import "fmt"

type ListNode struct {
    Val  int
    Next *ListNode
}

func (l *ListNode) String() string {
    // Build string representation
    result := ""
    curr := l
    for curr != nil {
        result += fmt.Sprintf("%d", curr.Val)
        if curr.Next != nil {
            result += " -> "
        }
        curr = curr.Next
    }
    result += " -> nil"
    return result
}

func appendToTail(head *ListNode, val int) *ListNode {
    newNode := &ListNode{Val: val}
    if head == nil {
        return newNode
    }
    curr := head
    for curr.Next != nil {
        curr = curr.Next
    }
    curr.Next = newNode
    return head
}

func prepend(head *ListNode, val int) *ListNode {
    return &ListNode{Val: val, Next: head}
}

func reverse(head *ListNode) *ListNode {
    var prev *ListNode
    curr := head
    for curr != nil {
        next := curr.Next // save next
        curr.Next = prev  // reverse
        prev = curr       // advance prev
        curr = next       // advance curr
    }
    return prev // new head
}

func hasCycle(head *ListNode) bool {
    if head == nil || head.Next == nil {
        return false
    }
    slow, fast := head, head
    for fast != nil && fast.Next != nil {
        slow = slow.Next
        fast = fast.Next.Next
        if slow == fast {
            return true
        }
    }
    return false
}

func main() {
    var head *ListNode
    for _, v := range []int{1, 2, 3, 4, 5} {
        head = appendToTail(head, v)
    }
    fmt.Println("Original:", head)  // 1 -> 2 -> 3 -> 4 -> 5 -> nil

    head = reverse(head)
    fmt.Println("Reversed:", head)  // 5 -> 4 -> 3 -> 2 -> 1 -> nil

    fmt.Println("Has cycle:", hasCycle(head))  // false
}
```

---

## 9. DevOps Angle

| Use Case | Why Linked List |
|----------|----------------|
| **CI/CD job queue** | Insert O(1) at head for new jobs, dequeue O(1) from tail |
| **Command history (undo/redo)** | Doubly linked list — undo backs up prev, redo advances next |
| **Log buffer** | Newest entries prepended at head, circular buffer for bounded memory |
| **Service mesh request routing** | Linked list of middleware handlers (add/remove O(1) at known position) |
| **Kubernetes container restart order** | Reverse linked list for graceful shutdown order |

```python
# Example: Command history with undo/redo
class CommandHistory:
    """Doubly linked list for undo/redo functionality."""
    def __init__(self):
        self.current = None  # last executed command
        self.head = None

    def execute(self, command: str) -> None:
        """Execute a new command. Clears any redos."""
        new_node = DListNode(command)
        if self.current:
            new_node.prev = self.current
            self.current.next = new_node
        else:
            self.head = new_node
        self.current = new_node

    def undo(self) -> Optional[str]:
        if not self.current:
            return None
        cmd = self.current.val
        self.current = self.current.prev
        return cmd

    def redo(self) -> Optional[str]:
        if not self.current or not self.current.next:
            return None
        self.current = self.current.next
        return self.current.val
```

---

## 10. Exercises

### Exercise 1: Implement Linked List

```python
# Implement SinglyLinkedList with:
# - __init__, __len__, __repr__
# - append(val) — add to tail
# - prepend(val) — add to head
# - delete(val) — delete first occurrence
# - find(val) — return bool
# - to_list() — convert to Python list

ll = SinglyLinkedList()
for v in [10, 20, 30]:
    ll.append(v)
assert len(ll) == 3
assert ll.to_list() == [10, 20, 30]
ll.prepend(5)
assert ll.to_list() == [5, 10, 20, 30]
ll.delete(20)
assert ll.to_list() == [5, 10, 30]
assert ll.find(10) == True
assert ll.find(99) == False
print("All tests passed!")
```

### Exercise 2: Floyd's Cycle Detection

```python
# Create a linked list with a cycle:
# 1 -> 2 -> 3 -> 4 -> 5
#           ^          |
#           |__________|

node1 = ListNode(1)
node2 = ListNode(2)
node3 = ListNode(3)
node4 = ListNode(4)
node5 = ListNode(5)
node1.next = node2
node2.next = node3
node3.next = node4
node4.next = node5
node5.next = node3  # cycle back to node3

assert has_cycle(node1) == True

# No cycle:
node_a = ListNode(1)
node_b = ListNode(2)
node_c = ListNode(3)
node_a.next = node_b
node_b.next = node_c
assert has_cycle(node_a) == False
```

### Exercise 3: Reverse a Linked List — Go

```go
// Implement reverse() in Go and test it
func reverse(head *ListNode) *ListNode {
    // Your implementation
}
```

### Exercise 4: Find Middle Node

```python
def find_middle(head: Optional[ListNode]) -> Optional[ListNode]:
    """Return the middle node using slow/fast pointers."""
    pass

# [1,2,3,4,5] → middle is 3
# [1,2,3,4]   → middle is 3 (second middle for even)
```

### Exercise 5: Merge Two Sorted Lists

```python
def merge_sorted(l1: Optional[ListNode], l2: Optional[ListNode]) -> Optional[ListNode]:
    """
    Merge two sorted linked lists into one sorted linked list.
    O(n + m) time.
    
    Example:
    l1: 1 -> 3 -> 5
    l2: 2 -> 4 -> 6
    Result: 1 -> 2 -> 3 -> 4 -> 5 -> 6
    """
    # Your implementation
    pass
```
