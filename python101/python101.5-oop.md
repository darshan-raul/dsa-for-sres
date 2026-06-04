# Python 101.5 — Object-Oriented Programming

**Module:** Python 101.5  
**Goal:** Master Python classes, dataclasses, inheritance, and ABCs with explicit cost models.  
**Prerequisites:** Python 101.1–101.4 (variables, control flow, functions, data structures).

---

## Why This Matters for DSA

Object-oriented programming in Python is how real DSA code is written:

| DSA Concept | Python Implementation | Why It Matters |
|-------------|----------------------|----------------|
| Linked list node | `@dataclass` | Clean, readable node definition |
| Tree node | `@dataclass` with children | Represents hierarchical data |
| Graph node | `@dataclass` with adjacency list | Represents vertices |
| Stack/Queue | Class with list/deque | Encapsulates operations |
| Abstract data type | ABC | Define interface, enforce implementation |

DevOps engineers already use classes every day (Kubernetes SDK, boto3, etc.). This module bridges "using classes" to "writing DSA-style classes."

---

## 1. Classes — The Basics

### `__init__` and `self`

```python
class Server:
    """Represents a compute server in your infrastructure."""
    
    # Class variable — shared across all instances
    region = "us-east-1"
    
    # Instance method — first parameter is always self
    def __init__(self, instance_id: str, instance_type: str, status: str = "pending"):
        """Initialize a new Server instance.
        
        Args:
            instance_id: AWS instance ID (e.g., 'i-0a1b2c3d')
            instance_type: Instance type (e.g., 't3.medium')
            status: Current status (default: 'pending')
        """
        # Instance variables — each instance has its own copy
        self.instance_id = instance_id
        self.instance_type = instance_type
        self.status = status
    
    def __repr__(self) -> str:
        """Human-readable representation for debugging."""
        return f"Server(id={self.instance_id}, type={self.instance_type}, status={self.status})"
    
    def __eq__(self, other: object) -> bool:
        """Servers are equal if they have the same instance_id."""
        if not isinstance(other, Server):
            return NotImplemented
        return self.instance_id == other.instance_id
    
    def is_running(self) -> bool:
        """Check if this server is in running state."""
        return self.status == "running"
    
    def migrate(self, new_region: str) -> None:
        """Simulate migrating to a new region."""
        print(f"Migrating {self.instance_id} from {self.region} to {new_region}")
        self.region = new_region

# Create instances
web01 = Server("i-0a1b2c3d", "t3.medium", "running")
db01 = Server("i-4e5f6g7h", "t3.large", "running")

print(web01)                          # Server(id=i-0a1b2c3d, type=t3.medium, status=running)
print(web01 == db01)                  # False — different instance IDs
print(web01.region)                   # us-east-1 — class variable
print(web01.is_running())             # True
web01.migrate("eu-west-1")            # Migrating i-0a1b2c3d from us-east-1 to eu-west-1
```

### Instance vs Class Variables — Critical Distinction

```python
class Container:
    region = "us-east-1"  # Class variable — shared by ALL instances
    
    def __init__(self, name: str, image: str):
        self.name = name        # Instance variable — unique per instance
        self.image = image      # Instance variable — unique per instance

c1 = Container("web", "nginx:1.21")
c2 = Container("api", "python:3.11")

print(c1.region)   # us-east-1 (class variable)
print(c2.region)   # us-east-1 (class variable)
print(c1.name)     # web (instance variable)
print(c2.name)     # api (instance variable)

# Modifying class variable affects ALL instances
Container.region = "eu-west-1"
print(c1.region)   # eu-west-1 — changed for c1 too
print(c2.region)   # eu-west-1 — changed for c2 too

# Modifying instance variable does NOT affect other instances
c1.name = "web-server"
print(c1.name)     # web-server
print(c2.name)     # api — unchanged
```

### `__repr__` vs `__str__`

```python
class LoadBalancer:
    def __init__(self, name: str, algorithm: str):
        self.name = name
        self.algorithm = algorithm
    
    def __repr__(self):
        """Unambiguous representation — for developers/debugging."""
        return f"LoadBalancer(name={self.name!r}, algorithm={self.algorithm!r})"
    
    def __str__(self):
        """Human-readable representation — for end users."""
        return f"LoadBalancer '{self.name}' using {self.algorithm}"

lb = LoadBalancer("prod-lb", "round-robin")
print(repr(lb))    # LoadBalancer(name='prod-lb', algorithm='round-robin')
print(str(lb))      # LoadBalancer 'prod-lb' using round-robin
print(lb)           # LoadBalancer 'prod-lb' using round-robin (str is default)
```

### `__eq__` — How Equality Works

```python
class Service:
    def __init__(self, name: str, port: int):
        self.name = name
        self.port = port
    
    def __eq__(self, other: object):
        if not isinstance(other, Service):
            return NotImplemented
        return self.name == other.name and self.port == other.port
    
    def __hash__(self):
        """Required if you want this object to be hashable (e.g., to use in set or as dict key)."""
        return hash((self.name, self.port))

s1 = Service("nginx", 80)
s2 = Service("nginx", 80)
s3 = Service("nginx", 8080)

print(s1 == s2)     # True — same name and port
print(s1 == s3)     # False — different port

# If __eq__ is defined but __hash__ is not, object becomes unhashable
# (custom classes are unhashable by default unless you explicitly define __hash__)

# Use in sets and as dict keys
service_set = {s1, s2, s3}
print(len(service_set))  # 2 — s1 and s2 are equal, one is deduplicated

service_map = {s1: ["web-01", "web-02"]}
print(service_map[s2])    # ['web-01', 'web-02'] — s1 == s2, so s2 finds s1's value
```

---

## 2. `@dataclass` — PEP 557

`@dataclass` auto-generates `__init__`, `__repr__`, and optionally `__eq__`, `__hash__`. It dramatically reduces boilerplate for data-holding classes.

### Basic Dataclass

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class Server:
    """Server dataclass — all fields are instance variables."""
    instance_id: str
    instance_type: str
    status: str = "pending"
    region: str = "us-east-1"
    cpu_utilization: Optional[float] = None

# Auto-generates:
# def __init__(self, instance_id: str, instance_type: str, status: str = "pending", region: str = "us-east-1", cpu_utilization: Optional[float] = None): ...

web01 = Server("i-0a1b2c3d", "t3.medium", "running", "us-east-1", 45.2)
print(web01)
# Server(instance_id='i-0a1b2c3d', instance_type='t3.medium', status='running', region='us-east-1', cpu_utilization=45.2)

# All the auto-generated methods:
print(repr(web01))  # Same as __repr__
print(web01 == Server("i-0a1b2c3d", "t3.medium", "running", "us-east-1", 45.2))  # True — same values
```

### `@dataclass` Options

```python
from dataclasses import dataclass, field
from typing import Optional

# frozen=True — immutable instance (like tuple)
@dataclass(frozen=True)
class ImmutableConfig:
    cluster_name: str
    version: str
    replicas: int

cfg = ImmutableConfig("prod-cluster", "v1.2.3", 5)
# cfg.replicas = 10  # FrozenInstanceError — cannot modify frozen dataclass

# auto_eq=False — disable auto-generated __eq__
@dataclass(auto_eq=False)
class CustomEq:
    name: str
    id: int
    
    def __eq__(self, other: object):
        if not isinstance(other, CustomEq):
            return NotImplemented
        return self.id == other.id  # Only compare by id, not name

# field() — for complex default values
@dataclass
class Service:
    name: str
    ports: list[int] = field(default_factory=list)  # Mutable default — use factory
    tags: dict[str, str] = field(default_factory=dict)  # Dict default via factory

svc = Service("nginx", ports=[80, 443])
print(svc)  # Service(name='nginx', ports=[80, 443], tags={})

# Compare to MUTABLE DEFAULT ERROR:
# DON'T DO THIS: ports=[] — all instances share the same list!
# DO THIS: ports=field(default_factory=list)
```

### DSA Nodes as Dataclasses

```python
from dataclass import dataclass
from typing import Optional, List

# Singly Linked List Node
@dataclass
class ListNode:
    """Node for a singly linked list."""
    value: int
    next: Optional['ListNode'] = None

# Build a linked list: 1 -> 2 -> 3 -> None
node3 = ListNode(3)
node2 = ListNode(2, node3)
node1 = ListNode(1, node2)

# Traverse
def traverse(head: Optional[ListNode]):
    current = head
    while current:
        print(current.value, end=" -> " if current.next else " -> None\n")
        current = current.next

traverse(node1)  # 1 -> 2 -> 3 -> None

# Tree Node
@dataclass
class TreeNode:
    """Node for a binary tree."""
    val: int
    left: Optional['TreeNode'] = None
    right: Optional['TreeNode'] = None

# Build a tree:
#       1
#      / \
#     2   3
#    / \
#   4   5
tree = TreeNode(1,
    left=TreeNode(2, left=TreeNode(4), right=TreeNode(5)),
    right=TreeNode(3)
)

# Graph Node (adjacency list representation)
@dataclass
class GraphNode:
    """Node for a graph using adjacency list."""
    val: int
    neighbors: List['GraphNode'] = field(default_factory=list)

a = GraphNode(0)
b = GraphNode(1)
c = GraphNode(2)
a.neighbors = [b, c]
b.neighbors = [c]
c.neighbors = []
```

---

## 3. Inheritance — Single and Multiple

### Basic Inheritance

```python
class BaseResource:
    """Base class for all cloud resources."""
    
    def __init__(self, resource_id: str, region: str):
        self.resource_id = resource_id
        self.region = region
    
    def __repr__(self):
        return f"{self.__class__.__name__}(id={self.resource_id}, region={self.region})"
    
    def get_arn(self) -> str:
        """Generate ARN for this resource."""
        return f"arn:aws:ec2:{self.region}:123456789:resource/{self.resource_id}"

class ComputeInstance(BaseResource):
    """EC2-style compute instance."""
    
    def __init__(self, resource_id: str, region: str, instance_type: str):
        super().__init__(resource_id, region)  # Call parent __init__
        self.instance_type = instance_type
    
    def __repr__(self):
        return f"ComputeInstance(id={self.resource_id}, type={self.instance_type}, region={self.region})"

instance = ComputeInstance("i-0a1b2c3d", "us-east-1", "t3.medium")
print(instance)              # ComputeInstance(id=i-0a1b2c3d, type=t3.medium, region=us-east-1)
print(instance.get_arn())    # arn:aws:ec2:us-east-1:123456789:resource/i-0a1b2c3d
print(isinstance(instance, ComputeInstance))     # True
print(isinstance(instance, BaseResource))        # True
```

### Multiple Inheritance and MRO

```python
class AuditMixin:
    """Mixin that adds audit capabilities."""
    
    def __init__(self):
        self.created_at = "2026-06-04"
        self.modified_at = "2026-06-04"
    
    def audit(self) -> str:
        return f"Created: {self.created_at}, Modified: {self.modified_at}"

class TaggableMixin:
    """Mixin that adds tagging capabilities."""
    
    def __init__(self):
        self.tags: dict[str, str] = {}
    
    def add_tag(self, key: str, value: str) -> None:
        self.tags[key] = value
    
    def get_tag(self, key: str) -> str:
        return self.tags.get(key, "")

class LoadBalancer(AuditMixin, TaggableMixin):
    """Load balancer with audit and tagging."""
    
    def __init__(self, name: str):
        super().__init__()  # Calls first parent in MRO
        self.name = name

lb = LoadBalancer("prod-lb")
lb.add_tag("env", "production")
print(lb.audit())    # Created: 2026-06-04, Modified: 2026-06-04
print(lb.tags)       # {'env': 'production'}

# MRO — Method Resolution Order
print(LoadBalancer.__mro__)
# (<class 'LoadBalancer'>, <class 'AuditMixin'>, <class 'TaggableMixin'>, <class 'object'>)

# When calling super().__init__(), Python follows MRO:
# 1. LoadBalancer.__init__ is called
# 2. super().__init__() follows MRO: LoadBalancer -> AuditMixin
# 3. AuditMixin.__init__ runs
# 4. If AuditMixin called super().__init__(), it would go to TaggableMixin
```

### MRO Diagram

```
A  B
|  |
C  D
|  |
E  F
 \/
 G
```

G's MRO: G → E → C → A → F → D → B → object

Python uses C3 linearization. You can view any class's MRO with `ClassName.__mro__`.

### `isinstance()` — Type Checking

```python
class Animal:
    pass

class Dog(Animal):
    pass

class Cat(Animal):
    pass

dog = Dog()
cat = Cat()

print(isinstance(dog, Dog))        # True
print(isinstance(dog, Animal))    # True — Dog inherits from Animal
print(isinstance(dog, Cat))        # False
print(isinstance("hello", str))    # True
print(isinstance([1, 2], list))    # True
print(isinstance({"a": 1}, dict))  # True

# With dataclasses
from dataclasses import dataclass

@dataclass
class Node:
    val: int

node = Node(5)
print(isinstance(node, Node))      # True
print(isinstance(node, object))    # True — everything inherits from object
```

---

## 4. ABC — Abstract Base Classes

ABC lets you define interfaces that subclasses MUST implement.

### Basic ABC Usage

```python
from abc import ABC, abstractmethod

class Stack(ABC):
    """Abstract base class for stack data structure."""
    
    @abstractmethod
    def push(self, item) -> None:
        """Add item to top of stack."""
        pass
    
    @abstractmethod
    def pop(self) -> None:
        """Remove and return item from top of stack."""
        pass
    
    @abstractmethod
    def peek(self) -> None:
        """Return top item without removing it."""
        pass
    
    @abstractmethod
    def is_empty(self) -> bool:
        """Return True if stack is empty."""
        pass

# Cannot instantiate abstract class
# stack = Stack()  # TypeError: Can't instantiate abstract class Stack with abstract methods push, pop, peek, is_empty

class ListStack(Stack):
    """Stack implemented with Python list."""
    
    def __init__(self):
        self._items: list = []
    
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

stack = ListStack()
stack.push(1)
stack.push(2)
print(stack.peek())   # 2
print(stack.pop())    # 2
print(stack.pop())    # 1
print(stack.is_empty())  # True
```

### ABC in DSA Context — Linked List Interface

```python
from abc import ABC, abstractmethod
from typing import Optional, Any

class LinkedList(ABC):
    """Abstract interface for linked list operations."""
    
    @abstractmethod
    def append(self, value: Any) -> None:
        """Append value to end of list."""
        pass
    
    @abstractmethod
    def prepend(self, value: Any) -> None:
        """Prepend value to start of list."""
        pass
    
    @abstractmethod
    def delete(self, value: Any) -> bool:
        """Delete first occurrence of value. Return True if found."""
        pass
    
    @abstractmethod
    def find(self, value: Any) -> Optional[Any]:
        """Find and return value, or None if not found."""
        pass
    
    @abstractmethod
    def __len__(self) -> int:
        """Return number of elements."""
        pass
    
    @abstractmethod
    def __iter__(self):
        """Return iterator over list elements."""
        pass

# Implementing class must implement ALL abstract methods or it's also abstract
class SinglyLinkedList(LinkedList):
    """Singly linked list implementation."""
    
    @dataclass
    class _Node:
        value: Any
        next: Optional['_Node'] = None
    
    def __init__(self):
        self._head: Optional[self._Node] = None
        self._size: int = 0
    
    def append(self, value: Any) -> None:
        new_node = self._Node(value)
        if not self._head:
            self._head = new_node
        else:
            current = self._head
            while current.next:
                current = current.next
            current.next = new_node
        self._size += 1
    
    def prepend(self, value: Any) -> None:
        new_node = self._Node(value, self._head)
        self._head = new_node
        self._size += 1
    
    def delete(self, value: Any) -> bool:
        if not self._head:
            return False
        if self._head.value == value:
            self._head = self._head.next
            self._size -= 1
            return True
        current = self._head
        while current.next and current.next.value != value:
            current = current.next
        if current.next:
            current.next = current.next.next
            self._size -= 1
            return True
        return False
    
    def find(self, value: Any) -> Optional[Any]:
        current = self._head
        while current:
            if current.value == value:
                return value
            current = current.next
        return None
    
    def __len__(self) -> int:
        return self._size
    
    def __iter__(self):
        current = self._head
        while current:
            yield current.value
            current = current.next

# Use it
ll = SinglyLinkedList()
for i in [1, 2, 3]:
    ll.append(i)
print(list(ll))  # [1, 2, 3]
```

---

## 5. Dunder Methods Deep Dive

Python uses "dunder" (double underscore) methods to define object behavior.

### `__init__`, `__repr__`, `__eq__`, `__hash__`

```python
from dataclasses import dataclass, field

@dataclass
class NetworkPacket:
    """Represents a network packet for simulation."""
    src_ip: str
    dst_ip: str
    protocol: str
    payload: str
    ttl: int = 64
    
    def __repr__(self) -> str:
        return f"Packet({self.src_ip} -> {self.dst_ip}, proto={self.protocol}, ttl={self.ttl})"
    
    def __eq__(self, other: object) -> bool:
        if not isinstance(other, NetworkPacket):
            return NotImplemented
        return (self.src_ip == other.src_ip and 
                self.dst_ip == other.dst_ip and 
                self.protocol == other.protocol)
    
    def __hash__(self) -> int:
        """Hash based on fields used in __eq__."""
        return hash((self.src_ip, self.dst_ip, self.protocol))
    
    def __lt__(self, other: 'NetworkPacket') -> bool:
        """Less-than for sorting packets."""
        return self.ttl < other.ttl

# These are used by Python built-ins
packets = [
    NetworkPacket("10.0.0.1", "10.0.0.2", "TCP", "GET /api", ttl=64),
    NetworkPacket("10.0.0.3", "10.0.0.2", "UDP", "DNS query", ttl=32),
    NetworkPacket("10.0.0.1", "10.0.0.2", "TCP", "POST /data", ttl=128),
]

# Sorting uses __lt__
packets.sort()  # Sorts by TTL
print(packets)
# [Packet(10.0.0.3 -> 10.0.0.2, proto=UDP, ttl=32),
#  Packet(10.0.0.1 -> 10.0.0.2, proto=TCP, ttl=64),
#  Packet(10.0.0.1 -> 10.0.0.2, proto=TCP, ttl=128)]

# Deduplication uses __hash__ and __eq__
unique_packets = set(packets)
print(f"Unique packets: {len(unique_packets)}")

# List containment uses __eq__
p = NetworkPacket("10.0.0.1", "10.0.0.2", "TCP", "GET /api", ttl=64)
print(p in packets)  # True — __eq__ compares src_ip, dst_ip, protocol
```

### `__len__`, `__iter__`, `__getitem__`

```python
from dataclasses import dataclass
from typing import Iterator

@dataclass
class BinaryTree:
    """Simple binary tree with iteration support."""
    value: int
    left: Optional['BinaryTree'] = None
    right: Optional['BinaryTree'] = None
    
    def __len__(self) -> int:
        """Count all nodes in tree."""
        left_size = len(self.left) if self.left else 0
        right_size = len(self.right) if self.right else 0
        return 1 + left_size + right_size
    
    def __iter__(self) -> Iterator[int]:
        """In-order iteration over tree values."""
        if self.left:
            yield from self.left
        yield self.value
        if self.right:
            yield from self.right
    
    def __getitem__(self, index: int) -> int:
        """Get value by in-order index."""
        values = list(self)
        return values[index]

# Build tree:
#     4
#    / \
#   2   6
#  / \
# 1   3
tree = BinaryTree(4,
    left=BinaryTree(2, left=BinaryTree(1), right=BinaryTree(3)),
    right=BinaryTree(6)
)

print(len(tree))                    # 6
print(list(tree))                   # [1, 2, 3, 4, 6]
print(tree[0])                      # 1 (leftmost)
print(tree[3])                      # 4 (root)
```

---

## 6. Class Design Patterns for DSA

### Composition Over Inheritance

```python
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class Queue:
    """Queue implemented using deque internally.
    
    Composition over inheritance — we USE a deque,
    not WE ARE a deque.
    """
    _data: deque = field(default_factory=deque)
    
    def enqueue(self, item) -> None:
        self._data.append(item)
    
    def dequeue(self):
        if self.is_empty():
            raise IndexError("dequeue from empty queue")
        return self._data.popleft()
    
    def peek(self):
        if self.is_empty():
            raise IndexError("peek from empty queue")
        return self._data[0]
    
    def is_empty(self) -> bool:
        return len(self._data) == 0
    
    def __len__(self) -> int:
        return len(self._data)
```

### Factory Pattern

```python
from dataclasses import dataclass

@dataclass
class TreeNode:
    val: int
    left: Optional['TreeNode'] = None
    right: Optional['TreeNode'] = None

class TreeNodeFactory:
    """Factory for creating tree nodes from list representations."""
    
    @staticmethod
    def from_list(values: list) -> Optional[TreeNode]:
        """Build tree from level-order list (like LeetCode).
        
        Example: [1, 2, 3, 4, 5, None, 6] ->
              1
             / \
            2   3
           /     \
          4       6
        """
        if not values:
            return None
        
        import collections
        root = TreeNode(values[0])
        queue = collections.deque([root])
        i = 1
        
        while queue and i < len(values):
            node = queue.popleft()
            
            # Left child
            if values[i] is not None:
                node.left = TreeNode(values[i])
                queue.append(node.left)
            i += 1
            
            # Right child
            if i < len(values) and values[i] is not None:
                node.right = TreeNode(values[i])
                queue.append(node.right)
            i += 1
        
        return root

# Use factory
tree = TreeNodeFactory.from_list([1, 2, 3, 4, 5, None, 6])
print(tree)  # TreeNode(val=1, left=TreeNode(val=2, ...), right=TreeNode(val=3, ...))
```

---

## Exercises

### Exercise 1: Implement `SinglyLinkedListNode` as a `@dataclass`

**Goal:** Create a clean, minimal linked list node using dataclass.

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class SinglyLinkedListNode:
    """Node for a singly linked list.
    
    Attributes:
        val: The value stored in this node.
        next: Reference to the next node, or None if this is the tail.
    """
    val: int
    next: Optional['SinglyLinkedListNode'] = None

# Build a small linked list: 1 -> 2 -> 3 -> None
node1 = SinglyLinkedListNode(1)
node2 = SinglyLinkedListNode(2)
node3 = SinglyLinkedListNode(3)
node1.next = node2
node2.next = node3

# Traverse
def print_list(head: Optional[SinglyLinkedListNode]):
    current = head
    result = []
    while current:
        result.append(str(current.val))
        current = current.next
    print(" -> ".join(result) + " -> None")

print_list(node1)  # 1 -> 2 -> 3 -> None

# Demonstrate immutability of fields (except next)
n = SinglyLinkedListNode(42)
print(n)  # SinglyLinkedListNode(val=42, next=None)

# You CAN modify next, which is how you build linked lists
n.next = SinglyLinkedListNode(99)
print(n)  # SinglyLinkedListNode(val=42, next=SinglyLinkedListNode(val=99, next=None))
```

**Solution approach:**
1. Use `@dataclass` to auto-generate `__init__` and `__repr__`
2. `val: int` for the node value
3. `next: Optional['SinglyLinkedListNode']` with default `None` for tail
4. Build list by linking nodes via `next` attribute

---

### Exercise 2: Implement a Stack Using Python List

**Goal:** Implement a stack with push/pop/peek/is_empty using a Python list as the underlying storage.

```python
class Stack:
    """LIFO stack implementation using Python list.
    
    Operations:
        push(item) -> None: Add item to top of stack
        pop() -> item: Remove and return top item
        peek() -> item: Return top item without removing
        is_empty() -> bool: Return True if stack is empty
        __len__() -> int: Return number of items
        __repr__() -> str: Human-readable representation
    """
    
    def __init__(self):
        self._items: list = []
    
    def push(self, item) -> None:
        """Add item to top of stack. O(1) operation."""
        self._items.append(item)
    
    def pop(self):
        """Remove and return top item. O(1) operation.
        
        Raises:
            IndexError: If stack is empty.
        """
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._items.pop()
    
    def peek(self):
        """Return top item without removing. O(1) operation.
        
        Raises:
            IndexError: If stack is empty.
        """
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._items[-1]
    
    def is_empty(self) -> bool:
        """Return True if stack has no items. O(1) operation."""
        return len(self._items) == 0
    
    def __len__(self) -> int:
        """Return number of items in stack. O(1) operation."""
        return len(self._items)
    
    def __repr__(self) -> str:
        return f"Stack(top={self._items[-1] if self._items else 'empty'}, size={len(self)})"

# Test it
stack = Stack()

# Push some elements
stack.push(1)
stack.push(2)
stack.push(3)
print(f"After pushing 1, 2, 3: {stack}")  # Stack(top=3, size=3)

# Peek
print(f"Peek: {stack.peek()}")  # 3 — stack unchanged

# Pop
print(f"Pop: {stack.pop()}")    # 3
print(f"Pop: {stack.pop()}")    # 2
print(f"After popping 2 elements: {stack}")  # Stack(top=1, size=1)

# Check empty
print(f"Is empty: {stack.is_empty()}")  # False

# Pop last element
stack.pop()
print(f"Is empty after popping all: {stack.is_empty()}")  # True

# Edge case: pop from empty
try:
    Stack().pop()
except IndexError as e:
    print(f"IndexError caught: {e}")
```

**Solution approach:**
1. Use a Python list as internal storage (`self._items`)
2. `push` → `append()` to end (O(1))
3. `pop` → `pop()` from end (O(1))
4. `peek` → access `[-1]` (O(1))
5. `is_empty` → `len(self._items) == 0`
6. `__len__` → return `len(self._items)`

---

### Exercise 3: Implement a Queue Using `collections.deque`

**Goal:** Implement a queue with enqueue/dequeue/peek/is_empty using deque.

```python
from collections import deque
from typing import Optional

class Queue:
    """FIFO queue implementation using collections.deque.
    
    Deque provides O(1) operations at both ends, perfect for queue.
    
    Operations:
        enqueue(item) -> None: Add item to back of queue
        dequeue() -> item: Remove and return front item
        peek() -> item: Return front item without removing
        is_empty() -> bool: Return True if queue is empty
        __len__() -> int: Return number of items
    """
    
    def __init__(self):
        self._data: deque = deque()
    
    def enqueue(self, item) -> None:
        """Add item to back of queue. O(1) operation."""
        self._data.append(item)
    
    def dequeue(self):
        """Remove and return front item. O(1) operation.
        
        Raises:
            IndexError: If queue is empty.
        """
        if self.is_empty():
            raise IndexError("dequeue from empty queue")
        return self._data.popleft()
    
    def peek(self):
        """Return front item without removing. O(1) operation.
        
        Raises:
            IndexError: If queue is empty.
        """
        if self.is_empty():
            raise IndexError("peek from empty queue")
        return self._data[0]
    
    def is_empty(self) -> bool:
        """Return True if queue has no items. O(1) operation."""
        return len(self._data) == 0
    
    def __len__(self) -> int:
        """Return number of items in queue. O(1) operation."""
        return len(self._data)
    
    def __repr__(self) -> str:
        front = self._data[0] if self._data else "empty"
        return f"Queue(front={front}, size={len(self)})"

# Test it
q = Queue()

# Enqueue some elements
q.enqueue("task-1")
q.enqueue("task-2")
q.enqueue("task-3")
print(f"After enqueuing 3 tasks: {q}")  # Queue(front=task-1, size=3)

# Peek
print(f"Peek: {q.peek()}")  # task-1 — queue unchanged

# Dequeue (FIFO)
print(f"Dequeue: {q.dequeue()}")  # task-1
print(f"Dequeue: {q.dequeue()}")  # task-2
print(f"After dequeuing 2: {q}")  # Queue(front=task-3, size=1)

# Check empty
print(f"Is empty: {q.is_empty()}")  # False

# Dequeue last element
q.dequeue()
print(f"Is empty after removing all: {q.is_empty()}")  # True

# Edge case: dequeue from empty
try:
    Queue().dequeue()
except IndexError as e:
    print(f"IndexError caught: {e}")

# Simulate BFS with the queue
print("\n=== BFS Simulation ===")
from collections import deque

def bfs_traverse(graph: dict, start: str):
    """Breadth-first search traversal using Queue."""
    visited = set()
    q = Queue()
    q.enqueue(start)
    
    traversal_order = []
    while q:
        node = q.dequeue()
        if node in visited:
            continue
        visited.add(node)
        traversal_order.append(node)
        
        # Enqueue all unvisited neighbors
        if node in graph:
            for neighbor in graph[node]:
                if neighbor not in visited:
                    q.enqueue(neighbor)
    
    return traversal_order

# Example graph: A -> B, C; B -> D; C -> D
graph = {
    "A": ["B", "C"],
    "B": ["D"],
    "C": ["D"],
    "D": []
}

print(f"BFS from A: {bfs_traverse(graph, 'A')}")  # ['A', 'B', 'C', 'D']
print(f"BFS from D: {bfs_traverse(graph, 'D')}")  # ['D']
```

**Solution approach:**
1. Use `collections.deque` as internal storage
2. `enqueue` → `append()` to right (O(1))
3. `dequeue` → `popleft()` from left (O(1))
4. `peek` → access `[0]` (O(1))
5. `is_empty` → `len(self._data) == 0`
6. Show BFS usage as practical example

---

### Exercise 4: Use ABC to Define an Abstract Stack Base Class

**Goal:** Create an abstract base class that defines the stack interface, then implement it.

```python
from abc import ABC, abstractmethod
from typing import Any

class AbstractStack(ABC):
    """Abstract base class defining the Stack interface.
    
    This ABC ensures any Stack implementation must provide:
    - push(item): Add item to top
    - pop(): Remove and return top item
    - peek(): Return top item without removing
    - is_empty(): Return bool indicating if stack is empty
    - __len__(): Return number of items
    """
    
    @abstractmethod
    def push(self, item: Any) -> None:
        """Add item to top of stack."""
        pass
    
    @abstractmethod
    def pop(self) -> Any:
        """Remove and return top item from stack.
        
        Raises:
            IndexError: If stack is empty.
        """
        pass
    
    @abstractmethod
    def peek(self) -> Any:
        """Return top item without removing.
        
        Raises:
            IndexError: If stack is empty.
        """
        pass
    
    @abstractmethod
    def is_empty(self) -> bool:
        """Return True if stack has no items."""
        pass
    
    @abstractmethod
    def __len__(self) -> int:
        """Return number of items in stack."""
        pass


class ListStack(AbstractStack):
    """Stack implementation backed by Python list."""
    
    def __init__(self):
        self._items: list = []
    
    def push(self, item: Any) -> None:
        self._items.append(item)
    
    def pop(self) -> Any:
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._items.pop()
    
    def peek(self) -> Any:
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._items[-1]
    
    def is_empty(self) -> bool:
        return len(self._items) == 0
    
    def __len__(self) -> int:
        return len(self._items)


class DequeStack(AbstractStack):
    """Stack implementation backed by deque (for comparison)."""
    
    def __init__(self):
        from collections import deque
        self._data: deque = deque()
    
    def push(self, item: Any) -> None:
        self._data.append(item)
    
    def pop(self) -> Any:
        if self.is_empty():
            raise IndexError("pop from empty stack")
        return self._data.pop()
    
    def peek(self) -> Any:
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._data[-1]
    
    def is_empty(self) -> bool:
        return len(self._data) == 0
    
    def __len__(self) -> int:
        return len(self._data)


# Test that both implementations satisfy the interface
def test_stack(stack: AbstractStack):
    """Test a stack implementation."""
    print(f"Testing {stack.__class__.__name__}...")
    
    # Push test
    stack.push("first")
    stack.push("second")
    assert len(stack) == 2
    assert not stack.is_empty()
    
    # Peek test
    assert stack.peek() == "second"
    assert len(stack) == 2  # peek doesn't remove
    
    # Pop test
    assert stack.pop() == "second"
    assert stack.pop() == "first"
    assert stack.is_empty()
    
    # Empty stack operations raise IndexError
    try:
        stack.pop()
        assert False, "Should have raised IndexError"
    except IndexError:
        pass
    
    try:
        stack.peek()
        assert False, "Should have raised IndexError"
    except IndexError:
        pass
    
    print(f"  All tests passed!")

# Test both implementations
test_stack(ListStack())
test_stack(DequeStack())

# Demonstrate polymorphism
stacks: list[AbstractStack] = [ListStack(), DequeStack()]
for s in stacks:
    s.push(1)
    s.push(2)
    print(f"{s.__class__.__name__}: {list(s._items if hasattr(s, '_items') else s._data)}")
```

**Solution approach:**
1. Define `AbstractStack(ABC)` with `@abstractmethod` decorated methods
2. Each method uses `pass` in the body (abstract)
3. `ListStack` and `DequeStack` both inherit from `AbstractStack`
4. Both must implement all abstract methods or they can't be instantiated
5. Demonstrate polymorphism: any `AbstractStack` subclass can be used interchangeably

---

## Summary

- **`__init__`**: Constructor. `self` references the instance being created.
- **`self`**: Reference to current instance. Required as first parameter of every instance method.
- **Instance variables**: Defined in `__init__` via `self.x = value`. Unique per instance.
- **Class variables**: Defined at class level. Shared across all instances.
- **`__repr__`**: Unambiguous string for developers. Format: `ClassName(field=value, ...)`
- **`__eq__`**: Equality comparison. If defined, consider defining `__hash__` for set/dict membership.
- **`@dataclass`**: Auto-generates `__init__`, `__repr__`, `__eq__`. Use `frozen=True` for immutability. Use `field(default_factory=...)` for mutable defaults.
- **Inheritance**: Use `super().__init__()` to call parent constructor. Python's MRO determines method resolution order.
- **`isinstance(obj, Class)`**: Returns True if obj is instance of Class or any subclass.
- **ABC / `@abstractmethod`**: Define interfaces. Subclasses MUST implement all abstract methods.

**DSA context**: Linked list nodes, tree nodes, and graph nodes are almost always dataclasses. Stack and Queue are typically classes that wrap `list` or `deque` with encapsulated operations.