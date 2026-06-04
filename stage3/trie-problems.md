# Stage 3 — Trie Problems

**Module:** stage3/trie-problems.md  
**Goal:** Apply tries to real problems — autocomplete, longest prefix, word search.  
**Prerequisites:** Stage 2/trees.md (tries), Stage 3/binary-search.md.

---

## 1. Trie Recap

Tries store strings efficiently and enable prefix-based operations.

```
Root
├── a
│   └── p
│       ├── p      → "app" (is_end)
│       └── l       → "apl" (is_end)
│           └── e   → "apple" (is_end)
├── b
│   └── o
│       └── o       → "book" (is_end)
└── c
    └── a
        └── t       → "cat" (is_end)
```

**Operations:**
- Insert: O(k) where k = word length
- Search: O(k)
- Prefix search: O(k)

---

## 2. Implement a Trie with Insert, Search, StartsWith

```python
from dataclasses import dataclass
from typing import Optional

@dataclass
class TrieNode:
    children: dict[str, 'TrieNode'] = None
    is_end: bool = False

    def __post_init__(self):
        if self.children is None:
            self.children = {}

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        node = self._find_node(word)
        return node is not None and node.is_end

    def starts_with(self, prefix: str) -> bool:
        return self._find_node(prefix) is not None

    def _find_node(self, path: str) -> Optional[TrieNode]:
        node = self.root
        for char in path:
            if char not in node.children:
                return None
            node = node.children[char]
        return node


trie = Trie()
trie.insert("apple")
trie.insert("app")
trie.insert("application")
trie.insert("apply")

print(trie.search("apple"))       # True
print(trie.search("app"))         # True
print(trie.search("appl"))        # False
print(trie.starts_with("appl"))   # True
print(trie.starts_with("bat"))    # False
```

---

## 3. Longest Common Prefix

Find the longest common prefix among an array of strings.

```python
def longest_common_prefix(strs: list[str]) -> str:
    """
    Method 1: Horizontal scanning.
    O(S) time where S = sum of all characters.
    """
    if not strs:
        return ""

    prefix = strs[0]
    for i in range(1, len(strs)):
        while not strs[i].startswith(prefix):
            prefix = prefix[:-1]
            if not prefix:
                return ""
    return prefix


def longest_common_prefix_trie(strs: list[str]) -> str:
    """
    Method 2: Use trie. Common prefix = path until branching or single child.
    O(S) time to build, O(k) to traverse.
    """
    if not strs:
        return ""

    root = TrieNode()
    # Insert all strings
    for word in strs:
        node = root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]

    # Walk down the trie as long as there's exactly one child and not end of a word
    prefix = ""
    node = root
    while len(node.children) == 1 and not node.is_end:
        char = next(iter(node.children))
        prefix += char
        node = node.children[char]

    return prefix


print(longest_common_prefix(["flower", "flow", "flight"]))      # "fl"
print(longest_common_prefix(["dog", "racecar", "car"]))          # ""
print(longest_common_prefix(["interspecies", "interstellar", "interstate"]))  # "inters"
```

---

## 4. Word Search II (Boggle Board)

Find all words on a board that exist in a trie.

```python
def find_words(board: list[list[str]], words: list[str]) -> list[str]:
    """
    Given a 2D board and a list of words, find all words on the board.
    Can move up/down/left/right.
    
    Approach: Build trie from words, then DFS from each board cell.
    Pruning: If current path has no match in trie, stop exploring.
    
    Time: O(M * N * 4^L) worst, but pruning makes it practical.
    Space: O(W * L) for trie + O(M*N) for visited.
    """
    # Build trie from word list
    trie = Trie()
    for word in words:
        trie.insert(word)

    rows, cols = len(board), len(board[0])
    result = []
    visited = [[False] * cols for _ in range(rows)]

    def dfs(r: int, c: int, node: TrieNode, path: str) -> None:
        char = board[r][c]

        # Check if this character leads to a word
        if char not in node.children:
            return

        child = node.children[char]
        path += char

        # If this is the end of a word, add to result
        if child.is_end:
            result.append(path)
            child.is_end = False  # avoid duplicates

        # Explore neighbors
        visited[r][c] = True
        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and not visited[nr][nc]:
                dfs(nr, nc, child, path)
        visited[r][c] = False

    # Start DFS from every cell
    for r in range(rows):
        for c in range(cols):
            dfs(r, c, trie.root, "")

    return result


board = [
    ['o', 'a', 'a', 'n'],
    ['e', 't', 'a', 'e'],
    ['i', 'h', 'k', 'r'],
    ['i', 'f', 'l', 'v'],
]
words = ["oath", "pea", "eat", "rain", "hklf", "fl"]
print(find_words(board, words))  # ['oath', 'eat', 'hklf', 'fl']
```

---

## 5. Replace Words

In a sentence, replace any word that begins with a dictionary prefix with the prefix.

```python
def replace_words(dictionary: list[str], sentence: str) -> str:
    """
    Build trie from dictionary. For each word in sentence,
    traverse trie until we find a word that ends (or reach a dead end).
    
    Time: O(D + S) where D = total chars in dictionary, S = sentence length.
    """
    trie = Trie()
    for word in dictionary:
        trie.insert(word)

    result = []
    for word in sentence.split():
        node = trie.root
        replacement = ""

        for char in word:
            if char not in node.children:
                break
            replacement += char
            node = node.children[char]
            if node.is_end:
                break

        # If no replacement found, use original word
        result.append(replacement if node.is_end else word)

    return " ".join(result)


dictionary = ["cat", "bat", "rat"]
sentence = "the cattle was rattled by the battery"
print(replace_words(dictionary, sentence))
# "the cat was rat by the bat"
```

---

## 6. Map Sum Pairs

Implement a MapSum class with `insert(key, val)` and `sum(prefix)`.

```python
class MapSum:
    """
    Insert key-val pair. If key already exists, overwrite.
    sum(prefix): return sum of all values for keys starting with prefix.
    
    Use a trie where each node stores the value contribution of that node.
    """
    def __init__(self):
        self.root = TrieNode()
        self.val_map = {}  # key -> original value (to calculate delta)

    def insert(self, key: str, val: int) -> None:
        delta = val - self.val_map.get(key, 0)
        self.val_map[key] = val

        node = self.root
        for char in key:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
            node.is_end = node.is_end  # placeholder, we track values differently

        # Update value at the end node (use a separate value attribute)
        # For simplicity, we'll use a different approach: just track at node level

    def sum(self, prefix: str) -> int:
        """Sum all values for keys starting with prefix."""
        node = self.root
        for char in prefix:
            if char not in node.children:
                return 0
            node = node.children[char]

        # DFS to sum all values under this node
        return self._sum_from_node(node)


# Better implementation using a value dict at nodes
class MapSum2:
    def __init__(self):
        self.trie = {}
        self.values = {}  # key -> val

    def insert(self, key: str, val: int) -> None:
        delta = val - self.values.get(key, 0)
        self.values[key] = val

        node = self.trie
        for char in key:
            if char not in node:
                node[char] = {}
            node = node[char]
            node['val'] = node.get('val', 0) + delta

    def sum(self, prefix: str) -> int:
        node = self.trie
        for char in prefix:
            if char not in node:
                return 0
            node = node[char]
        return node.get('val', 0)


# Test
ms = MapSum2()
ms.insert("apple", 3)
print(ms.sum("ap"))      # 3
ms.insert("app", 2)
print(ms.sum("ap"))      # 5 (apple=3 + app=2)
ms.insert("application", 4)
print(ms.sum("ap"))      # 9
ms.insert("apt", 1)
print(ms.sum("ap"))      # 10
print(ms.sum("bp"))      # 0
```

---

## 7. Design Add and Search Words Data Structure

Implement a data structure that supports `add_word(word)` and `search(word)` where `.` can match any character.

```python
class WordDictionary:
    """
    Add words and search with '.' wildcard matching any single character.
    Use trie. DFS on search with '.'.
    """
    def __init__(self):
        self.root = TrieNode()

    def add_word(self, word: str) -> None:
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        return self._dfs_search(word, self.root, 0)

    def _dfs_search(self, word: str, node: TrieNode, index: int) -> bool:
        if index == len(word):
            return node.is_end

        char = word[index]
        if char == '.':
            # Try all possible children
            for child in node.children.values():
                if self._dfs_search(word, child, index + 1):
                    return True
            return False
        else:
            if char not in node.children:
                return False
            return self._dfs_search(word, node.children[char], index + 1)


wd = WordDictionary()
wd.add_word("bad")
wd.add_word("dad")
wd.add_word("mad")

print(wd.search("pad"))   # False
print(wd.search("bad"))   # True
print(wd.search(".ad"))   # True
print(wd.search("b.."))   # True
print(wd.search("b.d"))   # False (b.d = exactly 3 chars, word "bad" is 3 chars but... wait)
# Actually "b.d" matches "bad" — b, any char, d. Let me trace:
# index 0: 'b' found → recurse
# index 1: '.' try all children of 'b' → 'a' is child → recurse
# index 2: 'd' found in 'a''s children → is_end = True → return True ✓
```

---

## 8. DevOps Angle

| Use Case | Example |
|----------|---------|
| **CLI auto-complete** | `kubectl get po<TAB>` — all resources starting with "po" |
| **Routing table** | Longest prefix match for IP routing |
| **Feature flag namespacing** | Match `auth.jwt.*` wildcard |
| **DNS prefix lookup** | Find all subdomains under `example.com` |
| **Log search** | Find all log entries starting with timestamp prefix |
| **Config key lookup** | Auto-complete nested config keys like `kubernetes.spec.replicas` |
| **API endpoint matching** | REST API route matching: `/users/{id}` pattern |

```python
# Example: Kubernetes config autocomplete
k8s_config_trie = Trie()
config_paths = [
    "spec.replicas",
    "spec.selector.matchLabels.app",
    "spec.containers[0].image",
    "spec.containers[0].ports[0].containerPort",
    "metadata.name",
    "metadata.namespace",
]

for path in config_paths:
    k8s_config_trie.insert(path)

print(k8s_config_trie.starts_with("spec"))                  # True
print(k8s_config_trie.starts_with("spec.containers"))      # True
print(k8s_config_trie.starts_with("spec.replicas"))        # True
print(k8s_config_trie.search("spec.replicas"))             # True (exact match)
print(k8s_config_trie.starts_with("metadata.labels"))      # False (not inserted)
```

---

## 9. Exercises

### Exercise 1: Implement Trie

```python
# Implement with:
# - insert(word)
# - search(word) — exact match
# - starts_with(prefix) — prefix match
# - get_all_words(prefix) — return all words starting with prefix
```

### Exercise 2: Longest Common Prefix

```python
assert longest_common_prefix(["dog","racecar","car"]) == ""
assert longest_common_prefix(["flower","flow","flight"]) == "fl"
```

### Exercise 3: Word Search

```python
# Given board:
# [['a','b'], ['c','d']]
# Words: ["ab","cd","abc","bd"]
# Find all words that exist in the board
```

### Exercise 4: Word Dictionary with Wildcard

```python
wd = WordDictionary()
wd.add_word("hello")
assert wd.search("hllo") == False
assert wd.search("h.llo") == True
assert wd.search("h.") == False  # h. needs 2 more chars after h
assert wd.search(".....") == True  # hello has 5 chars
```

### Exercise 5: Map Sum

```python
ms = MapSum2()
ms.insert("apple", 3)
assert ms.sum("ap") == 3
ms.insert("app", 2)
assert ms.sum("ap") == 5
ms.insert("application", 4)
assert ms.sum("ap") == 9
```