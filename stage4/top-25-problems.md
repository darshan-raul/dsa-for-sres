# Stage 4 — Top 25 Problems for DevOps Interviews

**Module:** stage4/top-25-problems.md  
**Goal:** The 25 problems you should be able to solve in your sleep — with full Python and Go solutions.

---

## Why These 25?

These cover every major pattern. If you can solve all 25 without hints, you have the foundation for any standard DSA interview. They appear frequently in DevOps/cloud infrastructure interviews because they map to real operations problems (finding pairs in logs, path finding in service meshes, tree traversal for Kubernetes resource hierarchies, etc.).

---

## Problem 1: Two Sum (Easy)

**Pattern:** Hash Map  
**Problem:** Given array of integers, return indices of two numbers that sum to target.

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    seen = {}  # value → index
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []


print(two_sum([2, 7, 11, 15], 9))   # [0, 1]
print(two_sum([3, 2, 4], 6))         # [1, 2]
print(two_sum([3, 3], 6))           # [0, 1]
# Time: O(n), Space: O(n)
```

```go
func twoSum(nums []int, target int) []int {
    seen := make(map[int]int)
    for i, num := range nums {
        complement := target - num
        if idx, ok := seen[complement]; ok {
            return []int{idx, i}
        }
        seen[num] = i
    }
    return nil
}

// Time: O(n), Space: O(n)
```

---

## Problem 2: Contains Duplicate (Easy)

**Pattern:** Hash Set  
**Problem:** Return true if array contains any duplicate.

```python
def contains_duplicate(nums: list[int]) -> bool:
    seen = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False

# Alternative: O(n) but uses more memory
# return len(nums) != len(set(nums))
```

```go
func containsDuplicate(nums []int) bool {
    seen := make(map[int]bool)
    for _, num := range nums {
        if seen[num] {
            return true
        }
        seen[num] = true
    }
    return false
}
```

---

## Problem 3: Valid Anagram (Easy)

**Pattern:** Hash Map  
**Problem:** Is `t` an anagram of `s`?

```python
from collections import Counter

def is_anagram(s: str, t: str) -> bool:
    return Counter(s) == Counter(t)


def is_anagram_no_counter(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False
    count = {}
    for c1, c2 in zip(s, t):
        count[c1] = count.get(c1, 0) + 1
        count[c2] = count.get(c2, 0) - 1
    return all(v == 0 for v in count.values())
```

```go
func isAnagram(s, t string) bool {
    if len(s) != len(t) {
        return false
    }
    count := make(map[rune]int)
    for _, c := range s {
        count[c]++
    }
    for _, c := range t {
        count[c]--
        if count[c] < 0 {
            return false
        }
    }
    return true
}
```

---

## Problem 4: Valid Palindrome (Easy)

**Pattern:** Two Pointer  
**Problem:** Is the string a palindrome ignoring non-alphanumeric characters?

```python
def is_palindrome(s: str) -> bool:
    # Clean string: keep only alphanumeric
    cleaned = ''.join(c.lower() for c in s if c.isalnum())

    # Two pointers from both ends
    left, right = 0, len(cleaned) - 1
    while left < right:
        if cleaned[left] != cleaned[right]:
            return False
        left += 1
        right -= 1
    return True


print(is_palindrome("A man, a plan, a canal: Panama"))  # True
print(is_palindrome("race a car"))  # False
print(is_palindrome(" "))  # True (empty/whitespace is palindrome)
```

```go
func isPalindrome(s string) bool {
    // Clean: keep alphanumeric only, lowercase
    var cleaned []rune
    for _, c := range s {
        if (c >= 'a' && c <= 'z') || (c >= 'A' && c <= 'Z') || (c >= '0' && c <= '9') {
            cleaned = append(cleaned, unicode.ToLower(c))
        }
    }

    left, right := 0, len(cleaned)-1
    for left < right {
        if cleaned[left] != cleaned[right] {
            return false
        }
        left++
        right--
    }
    return true
}
```

---

## Problem 5: Valid Parentheses (Easy)

**Pattern:** Stack  
**Problem:** Are all brackets properly matched?

```python
def is_valid(s: str) -> bool:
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


print(is_valid("()"))       # True
print(is_valid("()[]{}"))   # True
print(is_valid("(]"))       # False
print(is_valid("([)]"))     # False
print(is_valid("{[]}"))     # True
```

```go
func isValid(s string) bool {
    stack := make([]rune, 0)
    matching := map[rune]rune{')': '(', ']': '[', '}': '{'}

    for _, c := range s {
        if c == '(' || c == '[' || c == '{' {
            stack = append(stack, c)
        } else {
            if len(stack) == 0 || stack[len(stack)-1] != matching[c] {
                return false
            }
            stack = stack[:len(stack)-1]
        }
    }
    return len(stack) == 0
}
```

---

## Problem 6: Maximum Subarray (Kadane's Algorithm)

**Pattern:** Array / Greedy  
**Problem:** Find the contiguous subarray with the largest sum.

```python
def max_subarray(nums: list[int]) -> int:
    """
    Kadane's algorithm: keep track of max sum ending at current position.
    If current sum goes negative, reset to 0.
    Track global max along the way.
    O(n) time, O(1) space.
    """
    max_sum = nums[0]
    current_sum = nums[0]

    for num in nums[1:]:
        current_sum = max(num, current_sum + num)  # start fresh or extend
        max_sum = max(max_sum, current_sum)

    return max_sum


print(max_subarray([-2, 1, -3, 4, -1, 2, 1, -5, 4]))  # 6 (subarray [4,-1,2,1])
print(max_subarray([1]))                               # 1
print(max_subarray([5, 4, -1, 7, 8]))                # 23
```

```go
func maxSubarray(nums []int) int {
    maxSum := nums[0]
    curSum := nums[0]
    for i := 1; i < len(nums); i++ {
        if nums[i]+curSum > nums[i] {
            curSum = nums[i] + curSum
        } else {
            curSum = nums[i]
        }
        if curSum > maxSum {
            maxSum = curSum
        }
    }
    return maxSum
}
```

---

## Problem 7: Best Time to Buy/Sell Stock (Easy)

**Pattern:** Array  
**Problem:** One transaction — buy once, sell once. Max profit?

```python
def max_profit(prices: list[int]) -> int:
    """
    One pass: track min price seen so far, max profit at each step.
    O(n) time, O(1) space.
    """
    min_price = float('inf')
    max_profit = 0

    for price in prices:
        min_price = min(min_price, price)
        max_profit = max(max_profit, price - min_price)

    return max_profit


print(max_profit([7, 1, 5, 3, 6, 4]))  # 5 (buy at 1, sell at 6)
print(max_profit([7, 6, 4, 3, 1]))      # 0 (no profitable transaction)
```

```go
func maxProfit(prices []int) int {
    minPrice := prices[0]
    maxProfit := 0
    for i := 1; i < len(prices); i++ {
        if prices[i] < minPrice {
            minPrice = prices[i]
        }
        if prices[i]-minPrice > maxProfit {
            maxProfit = prices[i] - minPrice
        }
    }
    return maxProfit
}
```

---

## Problem 8: Longest Substring Without Repeating Characters (Medium)

**Pattern:** Sliding Window  
**Problem:** Find the longest substring without duplicate characters.

```python
def longest_substring(s: str) -> int:
    """
    Variable-size sliding window.
    Expand right, shrink left when duplicate is found.
    O(n) time, O(min(m, n)) space where m = alphabet size.
    """
    char_index = {}  # char → last seen index
    max_len = 0
    left = 0

    for right, char in enumerate(s):
        if char in char_index and char_index[char] >= left:
            left = char_index[char] + 1  # shrink window past old occurrence

        char_index[char] = right
        max_len = max(max_len, right - left + 1)

    return max_len


print(longest_substring("abcabcbb"))  # 3 ("abc")
print(longest_substring("bbbbb"))      # 1 ("b")
print(longest_substring("pwwkew"))     # 3 ("wke")
```

```go
func longestSubstring(s string) int {
    lastSeen := make(map[rune]int)
    maxLen := 0
    left := 0

    for right, c := range s {
        if idx, ok := lastSeen[c]; ok && idx >= left {
            left = idx + 1
        }
        lastSeen[c] = right
        if right-left+1 > maxLen {
            maxLen = right - left + 1
        }
    }
    return maxLen
}
```

---

## Problem 9: Container With Most Water (Medium)

**Pattern:** Two Pointer  
**Problem:** Two lines form a container. Find max area.

```python
def max_area(height: list[int]) -> int:
    """
    Two pointers from both ends. Move the shorter line inward.
    Greedy: moving the longer line can only decrease area.
    O(n) time, O(1) space.
    """
    left, right = 0, len(height) - 1
    max_area = 0

    while left < right:
        width = right - left
        h = min(height[left], height[right])
        max_area = max(max_area, width * h)

        # Move the shorter side (it can't produce a better result alone)
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1

    return max_area


print(max_area([1, 8, 6, 2, 5, 4, 8, 3, 7]))  # 49
```

```go
func maxArea(height []int) int {
    left, right := 0, len(height)-1
    maxArea := 0

    for left < right {
        width := right - left
        h := height[left]
        if height[right] < h {
            h = height[right]
        }
        if width*h > maxArea {
            maxArea = width * h
        }
        if height[left] < height[right] {
            left++
        } else {
            right--
        }
    }
    return maxArea
}
```

---

## Problem 10: Number of Islands (Medium)

**Pattern:** BFS/DFS  
**Problem:** Count islands in a 2D grid (connected land cells).

```python
from collections import deque

def num_islands(grid: list[list[str]]) -> int:
    if not grid:
        return 0

    rows, cols = len(grid), len(grid[0])
    islands = 0

    def bfs(r: int, c: int):
        queue = deque([(r, c)])
        grid[r][c] = '0'  # mark visited

        while queue:
            row, col = queue.popleft()
            for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
                nr, nc = row + dr, col + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == '1':
                    grid[nr][nc] = '0'
                    queue.append((nr, nc))

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                bfs(r, c)
                islands += 1

    return islands


grid = [
    ['1', '1', '0', '0', '0'],
    ['1', '1', '0', '0', '0'],
    ['0', '0', '1', '0', '0'],
    ['0', '0', '0', '1', '1'],
]
print(num_islands(grid))  # 3
```

```go
func numIslands(grid [][]byte) int {
    if len(grid) == 0 {
        return 0
    }
    rows, cols := len(grid), len(grid[0])
    islands := 0

    bfs := func(r, c int) {
        queue := [][2]int{{r, c}}
        grid[r][c] = '0'
        for len(queue) > 0 {
            p := queue[0]
            queue = queue[1:]
            for _, d := range [][2]int{{0, 1}, {0, -1}, {1, 0}, {-1, 0}} {
                nr, nc := p[0]+d[0], p[1]+d[1]
                if nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] == '1' {
                    grid[nr][nc] = '0'
                    queue = append(queue, [2]int{nr, nc})
                }
            }
        }
    }

    for r := 0; r < rows; r++ {
        for c := 0; c < cols; c++ {
            if grid[r][c] == '1' {
                bfs(r, c)
                islands++
            }
        }
    }
    return islands
}
```

---

## Problem 11: Binary Search (Easy)

**Pattern:** Binary Search  
**Problem:** Find target in sorted array. Return -1 if not found.

```python
def binary_search(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1

    while lo <= hi:
        mid = (lo + hi) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1

    return -1


print(binary_search([1, 2, 3, 4, 5], 4))   # 3
print(binary_search([1, 2, 3, 4, 5], 6))   # -1
```

```go
func binarySearch(nums []int, target int) int {
    lo, hi := 0, len(nums)-1
    for lo <= hi {
        mid := (lo + hi) / 2
        if nums[mid] == target {
            return mid
        } else if nums[mid] < target {
            lo = mid + 1
        } else {
            hi = mid - 1
        }
    }
    return -1
}
```

---

## Problem 12: Search in Rotated Array (Medium)

**Pattern:** Binary Search  
**Problem:** Array was rotated. Find target in O(log n).

```python
def search_rotated(nums: list[int], target: int) -> int:
    lo, hi = 0, len(nums) - 1

    while lo <= hi:
        mid = (lo + hi) // 2

        if nums[mid] == target:
            return mid

        # Determine which half is sorted
        if nums[lo] <= nums[mid]:  # left half is sorted
            if nums[lo] <= target < nums[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        else:  # right half is sorted
            if nums[mid] < target <= nums[hi]:
                lo = mid + 1
            else:
                hi = mid - 1

    return -1


print(search_rotated([4, 5, 6, 7, 0, 1, 2], 0))   # 4
print(search_rotated([4, 5, 6, 7, 0, 1, 2], 3))   # -1
```

```go
func searchRotated(nums []int, target int) int {
    lo, hi := 0, len(nums)-1

    for lo <= hi {
        mid := (lo + hi) / 2
        if nums[mid] == target {
            return mid
        }

        if nums[lo] <= nums[mid] { // left is sorted
            if nums[lo] <= target && target < nums[mid] {
                hi = mid - 1
            } else {
                lo = mid + 1
            }
        } else { // right is sorted
            if nums[mid] < target && target <= nums[hi] {
                lo = mid + 1
            } else {
                hi = mid - 1
            }
        }
    }
    return -1
}
```

---

## Problem 13: Reverse Linked List (Easy)

**Pattern:** Linked List  
**Problem:** Reverse a singly linked list.

```python
from typing import Optional

class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

def reverse_list(head: Optional[ListNode]) -> Optional[ListNode]:
    prev = None
    curr = head

    while curr:
        next_node = curr.next  # save next
        curr.next = prev       # reverse
        prev = curr            # advance prev
        curr = next_node        # advance curr

    return prev  # prev is now the new head


# Build and test
def build_list(values: list[int]) -> Optional[ListNode]:
    dummy = ListNode(0)
    curr = dummy
    for v in values:
        curr.next = ListNode(v)
        curr = curr.next
    return dummy.next

def to_list(head: Optional[ListNode]) -> list[int]:
    result = []
    while head:
        result.append(head.val)
        head = head.next
    return result

head = build_list([1, 2, 3, 4, 5])
print(to_list(reverse_list(head)))  # [5, 4, 3, 2, 1]
```

```go
type ListNode struct {
    Val  int
    Next *ListNode
}

func reverseList(head *ListNode) *ListNode {
    var prev *ListNode
    curr := head
    for curr != nil {
        next := curr.Next
        curr.Next = prev
        prev = curr
        curr = next
    }
    return prev
}
```

---

## Problem 14: Linked List Cycle (Easy)

**Pattern:** Floyd's Cycle Detection  
**Problem:** Detect if linked list has a cycle.

```python
def has_cycle(head: Optional[ListNode]) -> bool:
    if not head or not head.next:
        return False

    slow = head
    fast = head

    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True

    return False
```

```go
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
```

---

## Problem 15: Maximum Depth of Binary Tree (Easy)

**Pattern:** Tree/DFS  
**Problem:** Find max depth of binary tree.

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def max_depth(root: Optional[TreeNode]) -> int:
    if root is None:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))


# Test
root = TreeNode(3)
root.left = TreeNode(9)
root.right = TreeNode(20)
root.right.left = TreeNode(15)
root.right.right = TreeNode(7)
print(max_depth(root))  # 3
```

```go
type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

func maxDepth(root *TreeNode) int {
    if root == nil {
        return 0
    }
    left := maxDepth(root.Left)
    right := maxDepth(root.Right)
    if left > right {
        return left + 1
    }
    return right + 1
}
```

---

## Problem 16: Validate Binary Search Tree (Medium)

**Pattern:** BST/DFS  
**Problem:** Is this a valid BST?

```python
def is_valid_bst(root: Optional[TreeNode]) -> bool:
    def validate(node: Optional[TreeNode], min_val: float, max_val: float) -> bool:
        if node is None:
            return True
        if not (min_val < node.val < max_val):
            return False
        return (validate(node.left, min_val, node.val) and
                validate(node.right, node.val, max_val))

    return validate(root, float('-inf'), float('inf'))
```

```go
func isValidBST(root *TreeNode) bool {
    var validate func(node *TreeNode, min, max int) bool
    validate = func(node *TreeNode, min, max int) bool {
        if node == nil {
            return true
        }
        if node.Val <= min || node.Val >= max {
            return false
        }
        return validate(node.Left, min, node.Val) && validate(node.Right, node.Val, max)
    }
    return validate(root, -1<<63, 1<<63-1)
}
```

---

## Problem 17: Climbing Stairs (Easy)

**Pattern:** 1D DP (Fibonacci)  
**Problem:** How many ways to climb n stairs if you can take 1 or 2 steps at a time?

```python
def climb_stairs(n: int) -> int:
    """
    DP: ways[n] = ways[n-1] + ways[n-2]
    Base: ways[1] = 1, ways[2] = 2
    O(n) time, O(1) space (only keep last two).
    """
    if n <= 2:
        return n

    prev, curr = 1, 2
    for i in range(3, n + 1):
        prev, curr = curr, prev + curr

    return curr


print(climb_stairs(2))   # 2 (1+1, 2)
print(climb_stairs(3))   # 3 (1+1+1, 1+2, 2+1)
print(climb_stairs(5))   # 8
```

```go
func climbStairs(n int) int {
    if n <= 2 {
        return n
    }
    prev, curr := 1, 2
    for i := 3; i <= n; i++ {
        prev, curr = curr, prev+curr
    }
    return curr
}
```

---

## Problem 18: House Robber (Medium)

**Pattern:** 1D DP  
**Problem:** Rob houses along a street. Can't rob adjacent houses. Max profit?

```python
def house_robber(nums: list[int]) -> int:
    """
    DP: rob[i] = max(rob[i-1], rob[i-2] + nums[i])
    Either skip house i, or take it (and skip i-1).
    O(n) time, O(1) space.
    """
    if not nums:
        return 0
    if len(nums) == 1:
        return nums[0]

    prev, curr = nums[0], max(nums[0], nums[1])

    for i in range(2, len(nums)):
        prev, curr = curr, max(curr, prev + nums[i])

    return curr


print(house_robber([1, 2, 3, 1]))        # 4 (rob houses 1 and 3)
print(house_robber([2, 7, 9, 3, 1]))   # 12 (rob houses 1, 3, 5)
```

```go
func houseRobber(nums []int) int {
    if len(nums) == 0 {
        return 0
    }
    if len(nums) == 1 {
        return nums[0]
    }
    prev, curr := nums[0], max(nums[0], nums[1])
    for i := 2; i < len(nums); i++ {
        prev, curr = curr, max(curr, prev+nums[i])
    }
    return curr
}
```

---

## Problem 19: Merge Intervals (Medium)

**Pattern:** Array  
**Problem:** Merge overlapping intervals.

```python
def merge(intervals: list[list[int]]) -> list[list[int]]:
    if not intervals:
        return []

    # Sort by start time
    intervals.sort(key=lambda x: x[0])

    merged = [intervals[0]]

    for start, end in intervals[1:]:
        last_end = merged[-1][1]
        if start <= last_end:  # overlapping
            merged[-1][1] = max(last_end, end)
        else:
            merged.append([start, end])

    return merged


print(merge([[1, 3], [2, 6], [8, 10], [15, 18]]))  # [[1,6], [8,10], [15,18]]
print(merge([[1, 4], [4, 5]]))  # [[1, 5]]
```

```go
func merge(intervals [][]int) [][]int {
    if len(intervals) == 0 {
        return nil
    }
    sort.Slice(intervals, func(i, j int) bool {
        return intervals[i][0] < intervals[j][0]
    })
    merged := [][]int{intervals[0]}
    for _, interval := range intervals[1:] {
        if interval[0] <= merged[len(merged)-1][1] {
            last := merged[len(merged)-1]
            if interval[1] > last[1] {
                last[1] = interval[1]
            }
        } else {
            merged = append(merged, interval)
        }
    }
    return merged
}
```

---

## Problem 20: Coin Change (Medium)

**Pattern:** BFS (on amount)  
**Problem:** Min coins to make amount with given coin denominations.

```python
from collections import deque

def coin_change(coins: list[int], amount: int) -> int:
    """
    BFS on amount: each state is an amount, edges are coins.
    Find shortest path from 0 to amount.
    O(amount * len(coins)) time, O(amount) space.
    """
    if amount == 0:
        return 0

    queue = deque([0])
    visited = {0}
    steps = 0

    while queue:
        steps += 1
        for _ in range(len(queue)):  # process level by level
            current = queue.popleft()
            for coin in coins:
                nxt = current + coin
                if nxt == amount:
                    return steps
                if nxt < amount and nxt not in visited:
                    visited.add(nxt)
                    queue.append(nxt)

    return -1


print(coin_change([1, 2, 5], 11))   # 3 (5+5+1)
print(coin_change([2], 3))           # -1
print(coin_change([1], 0))           # 0
```

```go
func coinChange(coins []int, amount int) int {
    if amount == 0 {
        return 0
    }
    queue := []int{0}
    visited := map[int]bool{0: true}
    steps := 0

    for len(queue) > 0 {
        steps++
        for _, curr := range queue {
            for _, coin := range coins {
                nxt := curr + coin
                if nxt == amount {
                    return steps
                }
                if nxt < amount && !visited[nxt] {
                    visited[nxt] = true
                    queue = append(queue, nxt)
                }
            }
        }
        queue = nil // next level
    }
    return -1
}
```

---

## Problem 21: Word Search (Medium)

**Pattern:** DFS/Backtracking  
**Problem:** Find if word exists on board (move up/down/left/right).

```python
def exist(board: list[list[str]], word: str) -> bool:
    rows, cols = len(board), len(board[0])

    def dfs(r: int, c: int, index: int) -> bool:
        if index == len(word):
            return True

        if not (0 <= r < rows and 0 <= c < cols):
            return False

        if board[r][c] != word[index]:
            return False

        # Explore (mark visited by using a sentinel)
        temp = board[r][c]
        board[r][c] = '#'  # mark as visited

        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            if dfs(r + dr, c + dc, index + 1):
                return True

        board[r][c] = temp  # restore
        return False

    for r in range(rows):
        for c in range(cols):
            if dfs(r, c, 0):
                return True

    return False


board = [['A', 'B', 'C', 'E'], ['S', 'F', 'C', 'S'], ['A', 'D', 'E', 'E']]
print(exist(board, "ABCCED"))  # True
print(exist(board, "SEE"))      # True
print(exist(board, "ABCB"))     # False
```

---

## Problem 22: Course Schedule (Medium)

**Pattern:** Topological Sort  
**Problem:** Can you complete all courses given prerequisites?

```python
def can_finish(num_courses: int, prerequisites: list[list[int]]) -> bool:
    """
    Topological sort using Kahn's algorithm.
    If all courses can be scheduled (no cycle), return True.
    O(V + E) time.
    """
    from collections import defaultdict, deque

    graph = defaultdict(list)
    in_degree = [0] * num_courses

    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    queue = deque([i for i in range(num_courses) if in_degree[i] == 0])
    completed = 0

    while queue:
        course = queue.popleft()
        completed += 1

        for neighbor in graph[course]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    return completed == num_courses


print(can_finish(2, [[1, 0]]))           # True
print(can_finish(2, [[1, 0], [0, 1]]))    # False (cycle)
```

```go
func canFinish(numCourses int, prerequisites [][]int) bool {
    graph := make([][]int, numCourses)
    inDegree := make([]int, numCourses)

    for _, prereq := range prerequisites {
        graph[prereq[1]] = append(graph[prereq[1]], prereq[0])
        inDegree[prereq[0]]++
    }

    queue := make([]int, 0)
    for i := 0; i < numCourses; i++ {
        if inDegree[i] == 0 {
            queue = append(queue, i)
        }
    }

    completed := 0
    for len(queue) > 0 {
        course := queue[0]
        queue = queue[1:]
        completed++
        for _, neighbor := range graph[course] {
            inDegree[neighbor]--
            if inDegree[neighbor] == 0 {
                queue = append(queue, neighbor)
            }
        }
    }
    return completed == numCourses
}
```

---

## Problem 23: Generate Parentheses (Medium)

**Pattern:** Backtracking  
**Problem:** Generate all valid combinations of n pairs of parentheses.

```python
def generate_parentheses(n: int) -> list[str]:
    result = []

    def backtrack(open: int, close: int, path: str):
        if len(path) == 2 * n:
            result.append(path)
            return

        if open < n:
            backtrack(open + 1, close, path + '(')

        if close < open:
            backtrack(open, close + 1, path + ')')

    backtrack(0, 0, "")
    return result


print(generate_parentheses(3))
# ['((()))', '(()())', '(())()', '()(())', '()()()']
```

```go
func generateParentheses(n int) []string {
    result := []string{}
    var backtrack func(open, close int, path string)
    backtrack = func(open, close int, path string) {
        if len(path) == 2*n {
            result = append(result, path)
            return
        }
        if open < n {
            backtrack(open+1, close, path+"(")
        }
        if close < open {
            backtrack(open, close+1, path+")")
        }
    }
    backtrack(0, 0, "")
    return result
}
```

---

## Problem 24: Subsets (Medium)

**Pattern:** Backtracking / Bitmask  
**Problem:** Generate all subsets of a set.

```python
def subsets(nums: list[int]) -> list[list[int]]:
    """
    Method 1: Backtracking.
    For each element, either include or exclude it.
    O(n * 2^n) time.
    """
    result = []

    def backtrack(start: int, path: list[int]):
        result.append(path[:])  # copy
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1, path)
            path.pop()

    backtrack(0, [])
    return result


def subsets_bitmask(nums: list[int]) -> list[list[int]]:
    """
    Method 2: Bitmask.
    For each mask from 0 to 2^n - 1, include nums[i] if bit i is set.
    """
    n = len(nums)
    result = []

    for mask in range(1 << n):
        subset = []
        for i in range(n):
            if mask & (1 << i):
                subset.append(nums[i])
        result.append(subset)

    return result


nums = [1, 2, 3]
print(subsets(nums))
# [[], [1], [2], [1, 2], [3], [1, 3], [2, 3], [1, 2, 3]]
```

```go
func subsets(nums []int) [][]int {
    result := [][]int{}
    var backtrack func(start int, path []int)
    backtrack = func(start int, path []int) {
        subset := make([]int, len(path))
        copy(subset, path)
        result = append(result, subset)

        for i := start; i < len(nums); i++ {
            path = append(path, nums[i])
            backtrack(i+1, path)
            path = path[:len(path)-1]
        }
    }
    backtrack(0, []int{})
    return result
}
```

---

## Problem 25: Longest Increasing Subsequence (Medium)

**Pattern:** DP or Binary Search  
**Problem:** Find the length of the longest increasing subsequence.

```python
def length_of_lis(nums: list[int]) -> int:
    """
    DP O(n^2): lis[i] = max(lis[j] + 1) for all j < i where nums[j] < nums[i].
    Then take the max.
    """
    if not nums:
        return 0

    n = len(nums)
    lis = [1] * n

    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                lis[i] = max(lis[i], lis[j] + 1)

    return max(lis)


def length_of_lis_binary_search(nums: list[int]) -> int:
    """
    O(n log n) using patience sorting.
    tails[i] = smallest tail value of an increasing subsequence of length i+1.
    Use binary search to find where to place each number.
    """
    import bisect

    tails = []

    for num in nums:
        pos = bisect.bisect_left(tails, num)
        if pos == len(tails):
            tails.append(num)
        else:
            tails[pos] = num

    return len(tails)


print(length_of_lis([10, 9, 2, 5, 3, 7, 101, 18]))   # 4 ([2, 3, 7, 101])
print(length_of_lis([0, 1, 0, 3, 2, 3]))              # 4 ([0, 1, 2, 3])
print(length_of_lis_binary_search([10, 9, 2, 5, 3, 7, 101, 18]))  # 4
```

```go
func lengthOfLIS(nums []int) int {
    if len(nums) == 0 {
        return 0
    }
    n := len(nums)
    lis := make([]int, n)
    for i := range lis {
        lis[i] = 1
    }
    maxVal := 1
    for i := 1; i < n; i++ {
        for j := 0; j < i; j++ {
            if nums[j] < nums[i] && lis[j]+1 > lis[i] {
                lis[i] = lis[j] + 1
            }
        }
        if lis[i] > maxVal {
            maxVal = lis[i]
        }
    }
    return maxVal
}
```

---

## Quick Reference Table

| # | Problem | Pattern | Difficulty | NeetCode # |
|---|---------|---------|-----------|------------|
| 1 | Two Sum | Hash Map | Easy | #1 |
| 2 | Contains Duplicate | Hash Set | Easy | #2 |
| 3 | Valid Anagram | Hash Map | Easy | #7 |
| 4 | Valid Palindrome | Two Pointer | Easy | #13 |
| 5 | Valid Parentheses | Stack | Easy | #6 |
| 6 | Max Subarray (Kadane) | Array/Greedy | Easy | — |
| 7 | Best Time to Buy/Sell Stock | Array | Easy | #6 |
| 8 | Longest Substring | Sliding Window | Medium | #4 |
| 9 | Container With Most Water | Two Pointer | Medium | #15 |
| 10 | Number of Islands | BFS/DFS | Medium | #25 |
| 11 | Binary Search | Binary Search | Easy | #11 |
| 12 | Search in Rotated Array | Binary Search | Medium | #33 |
| 13 | Reverse Linked List | Linked List | Easy | #18 |
| 14 | Linked List Cycle | Floyd's Cycle | Easy | #20 |
| 15 | Max Depth of Binary Tree | Tree/DFS | Easy | #28 |
| 16 | Validate BST | BST/DFS | Medium | #31 |
| 17 | Climbing Stairs | 1D DP | Easy | #42 |
| 18 | House Robber | 1D DP | Medium | #47 |
| 19 | Merge Intervals | Array | Medium | #55 |
| 20 | Coin Change | BFS | Medium | #43 |
| 21 | Word Search | DFS/Backtrack | Medium | #27 |
| 22 | Course Schedule | Topological Sort | Medium | #37 |
| 23 | Generate Parentheses | Backtracking | Medium | #57 |
| 24 | Subsets | Backtracking | Medium | #59 |
| 25 | Longest Increasing Subsequence | DP/Binary Search | Medium | #44 |