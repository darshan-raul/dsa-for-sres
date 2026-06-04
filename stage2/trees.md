# Stage 2 — Trees

**Module:** stage2/trees.md  
**Goal:** Understand trees — BST, traversals, and tries.  
**Prerequisites:** Stage 1 (Big-O, recursion), Python 101.5 (OOP/dataclasses).

---

## 1. What Is a Tree?

A tree is a hierarchical structure with a **root** node, **children**, and **leaves**.

```
Binary Tree:

         10          ← root
        /  \
       5    15      ← internal nodes
      / \     \
     2   7    20    ← leaves
```

**Key terminology:**
- **Root**: top node (no parent)
- **Edge**: connection between parent and child
- **Leaf**: node with no children
- **Depth**: number of edges from root to node
- **Height**: number of edges from node to deepest leaf
- **Subtree**: a node and all its descendants

**vs Linked List:** A linked list is a degenerate tree with max 1 child per node.

---

## 2. Binary Tree

Each node has at most 2 children: **left** and **right**.

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class TreeNode:
    val: int
    left: Optional['TreeNode'] = None
    right: Optional['TreeNode'] = None
```

---

## 3. Binary Search Tree (BST)

BST = Binary Search Tree: for every node:
- All values in **left subtree** < node value
- All values in **right subtree** > node value

This makes search O(log n) on average — like a binary search in a sorted array.

```
BST example:

         8
        / \
       3   10
      / \    \
     1   6    14
        / \   /
       4   7 13
```

### BST Insert

```python
def bst_insert(root: Optional[TreeNode], val: int) -> TreeNode:
    """Insert val into BST. O(log n) average, O(n) worst (sorted insert)."""
    if root is None:
        return TreeNode(val)

    if val < root.val:
        root.left = bst_insert(root.left, val)
    else:
        root.right = bst_insert(root.right, val)

    return root

# Iterative version (avoids stack overflow for deep trees)
def bst_insert_iterative(root: Optional[TreeNode], val: int) -> TreeNode:
    if root is None:
        return TreeNode(val)

    curr = root
    while True:
        if val < curr.val:
            if curr.left is None:
                curr.left = TreeNode(val)
                break
            curr = curr.left
        else:
            if curr.right is None:
                curr.right = TreeNode(val)
                break
            curr = curr.right
    return root
```

### BST Search

```python
def bst_search(root: Optional[TreeNode], target: int) -> bool:
    """Search BST. O(log n) average, O(n) worst."""
    if root is None:
        return False
    if target == root.val:
        return True
    elif target < root.val:
        return bst_search(root.left, target)
    else:
        return bst_search(root.right, target)
```

### BST Delete (3 Cases)

```python
def bst_delete(root: Optional[TreeNode], val: int) -> Optional[TreeNode]:
    """
    Delete node with val from BST. Three cases:
    1. Leaf node: remove directly
    2. One child: replace node with its child
    3. Two children: find inorder successor (smallest in right subtree), replace, delete successor
    """
    if root is None:
        return None

    if val < root.val:
        root.left = bst_delete(root.left, val)
    elif val > root.val:
        root.right = bst_delete(root.right, val)
    else:
        # Found the node to delete
        if root.left is None:
            return root.right
        if root.right is None:
            return root.left

        # Two children: find inorder successor (min in right subtree)
        successor = bst_min(root.right)
        root.val = successor.val
        root.right = bst_delete(root.right, successor.val)

    return root

def bst_min(node: TreeNode) -> TreeNode:
    """Find minimum node in subtree (go left until you can't)."""
    curr = node
    while curr.left:
        curr = curr.left
    return curr
```

### BST Weakness: Can Degenerate to Linked List

If you insert `[1, 2, 3, 4, 5, 6]` into a BST, you get a chain — search becomes O(n). That's why **balanced** trees (AVL, Red-Black) exist in production databases. But for DSA interview prep, the average case is what matters.

---

## 4. Tree Traversals

There are 4 fundamental ways to visit every node in a tree:

### Inorder (Left, Root, Right)

```python
def inorder(root: Optional[TreeNode]) -> list[int]:
    """Inorder traversal — for BST, gives sorted order."""
    result = []
    def traverse(node):
        if node is None:
            return
        traverse(node.left)
        result.append(node.val)
        traverse(node.right)
    traverse(root)
    return result

# BST inorder: [1, 3, 4, 6, 7, 8, 10, 13, 14, 20]
```

### Preorder (Root, Left, Right)

```python
def preorder(root: Optional[TreeNode]) -> list[int]:
    """Preorder — root visited first. Useful for copying/cloning trees."""
    result = []
    def traverse(node):
        if node is None:
            return
        result.append(node.val)
        traverse(node.left)
        traverse(node.right)
    traverse(root)
    return result
```

### Postorder (Left, Right, Root)

```python
def postorder(root: Optional[TreeNode]) -> list[int]:
    """Postorder — useful for deletion (children before parent)."""
    result = []
    def traverse(node):
        if node is None:
            return
        traverse(node.left)
        traverse(node.right)
        result.append(node.val)
    traverse(root)
    return result
```

### Level-Order (BFS)

```python
from collections import deque

def level_order(root: Optional[TreeNode]) -> list[list[int]]:
    """BFS — visit level by level. Returns list of levels."""
    if root is None:
        return []

    result = []
    queue = deque([root])

    while queue:
        level_size = len(queue)
        level = []
        for _ in range(level_size):
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)

    return result
```

### Iterative Traversals (No Recursion)

```python
def inorder_iterative(root: Optional[TreeNode]) -> list[int]:
    """Inorder without recursion — use explicit stack."""
    result = []
    stack = []
    curr = root

    while curr or stack:
        # Go all the way left
        while curr:
            stack.append(curr)
            curr = curr.left

        # Process node
        curr = stack.pop()
        result.append(curr.val)

        # Go right
        curr = curr.right

    return result

def preorder_iterative(root: Optional[TreeNode]) -> list[int]:
    """Preorder without recursion."""
    if root is None:
        return []

    result = []
    stack = [root]

    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.right:  # push right first so left is processed first
            stack.append(node.right)
        if node.left:
            stack.append(node.left)

    return result
```

---

## 5. Go — Binary Tree

```go
package main

import "fmt"

type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

func (t *TreeNode) String() string {
    if t == nil {
        return "nil"
    }
    return fmt.Sprintf("TreeNode(Val=%d, Left=%s, Right=%s)", t.Val, t.Left, t.Right)
}

func inorder(root *TreeNode) []int {
    result := []int{}
    var traverse func(*TreeNode)
    traverse = func(n *TreeNode) {
        if n == nil {
            return
        }
        traverse(n.Left)
        result = append(result, n.Val)
        traverse(n.Right)
    }
    traverse(root)
    return result
}

func preorder(root *TreeNode) []int {
    result := []int{}
    var traverse func(*TreeNode)
    traverse = func(n *TreeNode) {
        if n == nil {
            return
        }
        result = append(result, n.Val)
        traverse(n.Left)
        traverse(n.Right)
    }
    traverse(root)
    return result
}

func postorder(root *TreeNode) []int {
    result := []int{}
    var traverse func(*TreeNode)
    traverse = func(n *TreeNode) {
        if n == nil {
            return
        }
        traverse(n.Left)
        traverse(n.Right)
        result = append(result, n.Val)
    }
    traverse(root)
    return result
}

func levelOrder(root *TreeNode) [][]int {
    if root == nil {
        return nil
    }
    result := [][]int{}
    queue := []*TreeNode{root}

    for len(queue) > 0 {
        levelSize := len(queue)
        level := []int{}
        for i := 0; i < levelSize; i++ {
            node := queue[0]
            queue = queue[1:]
            level = append(level, node.Val)
            if node.Left != nil {
                queue = append(queue, node.Left)
            }
            if node.Right != nil {
                queue = append(queue, node.Right)
            }
        }
        result = append(result, level)
    }
    return result
}

func bstInsert(root *TreeNode, val int) *TreeNode {
    if root == nil {
        return &TreeNode{Val: val}
    }
    if val < root.Val {
        root.Left = bstInsert(root.Left, val)
    } else {
        root.Right = bstInsert(root.Right, val)
    }
    return root
}

func bstSearch(root *TreeNode, target int) bool {
    if root == nil {
        return false
    }
    if target == root.Val {
        return true
    } else if target < root.Val {
        return bstSearch(root.Left, target)
    } else {
        return bstSearch(root.Right, target)
    }
}

func main() {
    // Build BST: 8 / \ 3 10 / \ \ 1 6 14 / \ / 4 7 13
    root := &TreeNode{Val: 8}
    root = bstInsert(root, 3)
    root = bstInsert(root, 10)
    root = bstInsert(root, 1)
    root = bstInsert(root, 6)
    root = bstInsert(root, 14)
    root = bstInsert(root, 4)
    root = bstInsert(root, 7)
    root = bstInsert(root, 13)

    fmt.Println("Inorder (sorted):", inorder(root))    // [1 3 4 6 7 8 10 13 14]
    fmt.Println("Preorder:", preorder(root))             // [8 3 1 6 4 7 10 14 13]
    fmt.Println("Postorder:", postorder(root))           // [1 4 7 6 3 13 14 10 8]
    fmt.Println("Level order:", levelOrder(root))       // [[8] [3 10] [1 6 14] [4 7 13]]

    fmt.Println("Search 6:", bstSearch(root, 6))  // true
    fmt.Println("Search 9:", bstSearch(root, 9))  // false
}
```

---

## 6. Tries (Prefix Trees)

A **Trie** stores strings. Each node represents a character. Common prefix is shared.

```
Trie for ["cat", "car", "card", "care", "dog"]:

root
├── c
│   └── a
│       ├── t (*)      ← "cat"
│       └── r
│           ├── *       ← "car"
│           ├── d (*)    ← "card"
│           └── e (*)    ← "care"
└── d
    └── o
        └── g (*)       ← "dog"
```

**Why not a hash map?** Hash map can't do prefix search (all words starting with "ca"). Trie can.

**Cost model:**
- Insert word: O(k) where k = word length
- Search word: O(k)
- Search prefix: O(k)
- Space: O(ALPHABET_SIZE × k × n) — but shared prefixes save space in practice

### Python Trie Implementation

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class TrieNode:
    """Trie node — children map char -> TrieNode."""
    children: dict[str, 'TrieNode'] = None
    is_end: bool = False

    def __post_init__(self):
        if self.children is None:
            self.children = {}

class Trie:
    """Trie (prefix tree) for string operations."""
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        """Insert word into trie. O(k) time."""
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        """Check if word exists in trie. O(k) time."""
        node = self._find_node(word)
        return node is not None and node.is_end

    def starts_with(self, prefix: str) -> bool:
        """Check if any word starts with prefix. O(k) time."""
        return self._find_node(prefix) is not None

    def _find_node(self, path: str) -> Optional[TrieNode]:
        """Follow path, return node (may not be end of word)."""
        node = self.root
        for char in path:
            if char not in node.children:
                return None
            node = node.children[char]
        return node

    def autocomplete(self, prefix: str) -> list[str]:
        """Find all words starting with prefix."""
        node = self._find_node(prefix)
        if node is None:
            return []

        results = []
        self._collect_words(node, prefix, results)
        return results

    def _collect_words(self, node: TrieNode, path: str, results: list[str]) -> None:
        """Recursively collect all words from this node."""
        if node.is_end:
            results.append(path)

        for char, child in node.children.items():
            self._collect_words(child, path + char, results)


# Demo
trie = Trie()
for word in ["cat", "car", "card", "care", "careful", "dog"]:
    trie.insert(word)

print(trie.search("car"))          # True
print(trie.search("care"))         # True
print(trie.search("cart"))         # False
print(trie.starts_with("car"))     # True
print(trie.starts_with("ca"))      # True
print(trie.starts_with("do"))      # True
print(trie.autocomplete("car"))    # ['car', 'card', 'care', 'careful']
print(trie.autocomplete("ca"))     # ['cat', 'car', 'card', 'care', 'careful']
print(trie.autocomplete("c"))      # ['cat', 'car', 'card', 'care', 'careful']
```

### DevOps Use Cases for Tries

| Use Case | Example |
|----------|---------|
| **CLI auto-complete** | `kubectl get po<TAB>` — show all resources starting with "po" |
| **Routing table** | Longest prefix match for IP routing |
| **DNS resolution** | TLD lookup in DNS trie |
| **Log filtering** | Filter logs starting with a prefix |
| **Feature flag namespacing** | `auth.jwt.*` wildcard matching |

---

## 7. DevOps Angle

```python
# Kubernetes resource hierarchy as tree traversal
def find_pods_in_namespace(k8s_client, namespace: str) -> list[str]:
    """
    Simulate namespace → pods → containers traversal.
    Use level-order (BFS) to find all pods.
    """
    # BFS over a simulated tree
    pass

# DNS resolution as trie (simplified)
dns_trie = Trie()
for domain, ip in [("api.example.com", "1.2.3.4"),
                   ("api.staging.example.com", "5.6.7.8"),
                   ("api.prod.example.com", "9.10.11.12")]:
    dns_trie.insert(domain)

# Find all subdomains of example.com
print(dns_trie.autocomplete("example.com"))  # []
# Domain isn't a prefix of itself... let's think:
# We need to insert in reverse: com.example.api...
# In practice: use a proper DNS library

# Routing table longest prefix match
routes = Trie()
routes.insert("10.0.0.0/8", "local")
routes.insert("10.1.0.0/16", "us-east-1")
routes.insert("10.1.1.0/24", "us-east-1a")
# Longest prefix match for 10.1.1.50 → "us-east-1a"
```

---

## 8. Common Patterns

### Height of a Tree

```python
def height(root: Optional[TreeNode]) -> int:
    """Height = number of edges on longest path from root to leaf."""
    if root is None:
        return -1  # -1 for empty tree, 0 for single node
    return 1 + max(height(root.left), height(root.right))
```

### Check if Balanced

```python
def is_balanced(root: Optional[TreeNode]) -> bool:
    """
    A tree is balanced if left and right subtrees differ in height by at most 1.
    O(n) time.
    """
    def check(node: Optional[TreeNode]) -> tuple[int, bool]:
        # returns (height, is_balanced)
        if node is None:
            return 0, True

        left_height, left_balanced = check(node.left)
        right_height, right_balanced = check(node.right)

        current_balanced = (left_balanced and right_balanced and
                            abs(left_height - right_height) <= 1)
        return max(left_height, right_height) + 1, current_balanced

    _, balanced = check(root)
    return balanced
```

### Lowest Common Ancestor (LCA)

```python
def lca(root: Optional[TreeNode], p: int, q: int) -> Optional[TreeNode]:
    """
    Find lowest common ancestor of nodes with values p and q.
    O(n) time.
    """
    if root is None:
        return None
    if root.val in (p, q):
        return root

    left = lca(root.left, p, q)
    right = lca(root.right, p, q)

    if left and right:
        return root   # p and q are in different subtrees
    return left or right
```

---

## 9. Exercises

### Exercise 1: BST Implementation

```python
# Build a BST: insert 8, 3, 10, 1, 6, 14, 4, 7, 13
# Then verify traversals:
# inorder: [1, 3, 4, 6, 7, 8, 10, 13, 14]
# preorder: [8, 3, 1, 6, 4, 7, 10, 14, 13]
# postorder: [1, 4, 7, 6, 3, 13, 14, 10, 8]
# level_order: [[8], [3, 10], [1, 6, 14], [4, 7, 13]]
```

### Exercise 2: Validate BST

```python
def is_valid_bst(root: Optional[TreeNode]) -> bool:
    """
    Check if a tree is a valid BST.
    O(n) time.
    
    Hint: Track min/max bounds for each subtree.
    For left child: max must be < current node.val
    For right child: min must be > current node.val
    """
    def validate(node, min_val, max_val):
        # Your code
        pass
    return validate(root, float('-inf'), float('inf'))
```

### Exercise 3: Kth Smallest in BST

```python
def kth_smallest(root: Optional[TreeNode], k: int) -> int:
    """
    Return the kth smallest value in BST.
    O(H + k) time where H = height.
    
    Hint: Inorder traversal gives sorted order.
    """
    # Your code
    pass

# For BST [8, 3, 10, 1, 6, 14, 4, 7, 13]:
# kth_smallest(root, 1) = 1
# kth_smallest(root, 3) = 4
# kth_smallest(root, 7) = 13
```

### Exercise 4: Implement a Trie

```python
# Insert: "apple", "app", "apricot", "banana"
# Verify:
# trie.search("apple") == True
# trie.search("app") == True
# trie.search("appl") == False
# trie.starts_with("ap") == True
# trie.autocomplete("ap") includes "apple", "app", "apricot"
```

### Exercise 5: Go — Trie Implementation

```go
// Implement a Trie in Go with Insert, Search, StartsWith, and Autocomplete
```
