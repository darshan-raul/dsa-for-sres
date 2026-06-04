# Stage 4 — NeetCode 75 Guide

**Module:** stage4/neetcode75-guide.md  
**Goal:** All 75 problems organized by pattern with difficulty, link, and key insight.

---

## How to Use This Guide

Each problem maps to a Stage 3 module. When a problem gives you trouble, the Stage 3 module is your review material.

- **Easy**: 15–20 min target. If taking 30+ min, mark for review.
- **Medium**: 25–30 min target. If taking 45+ min, mark for review.
- **Hard**: 35–45 min target. Focus on approach, not completeness.

---

## NeetCode 75 Problems

### Array / String (12 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 1 | Two Sum | Easy | Hash Map | Complement approach, O(n) |
| 2 | Contains Duplicate | Easy | Hash Set | len() vs len(set()) shortcut |
| 3 | Maximum Energy | Easy | Sliding Window | Kadane's algorithm is simpler than sliding window |
| 4 | Longest Substring Without Repeating Characters | Medium | Sliding Window | Variable-size window, expand right, shrink left |
| 5 | Longest Repeating Character Replacement | Medium | Sliding Window | Track max frequency, expand until valid |
| 6 | Best Time to Buy/Sell Stock | Easy | Array | One pass: max profit = max minus min seen so far |
| 7 | Valid Anagram | Easy | Hash Map | Sorted strings OR character count |
| 8 | Valid Parentheses | Easy | Stack | Match each closing bracket to the last open one |
| 9 | Product of Array Except Self | Medium | Array | Prefix/suffix, O(n) without division |
| 10 | Find All Anagrams in a String | Medium | Sliding Window | Fixed-size window, compare char counts |
| 11 | Search in Rotated Array | Medium | Binary Search | Which half is sorted? Decide which side to search |
| 12 | String Encode and Decode | Medium | Design | Key: store length prefix or use delimiter detection |

---

### Two Pointers (5 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 13 | Valid Palindrome | Easy | Two Pointer | Clean string first (alphanumeric only), then compare |
| 14 | Two Sum II — Input array is sorted | Easy | Two Pointer | Start at both ends, move based on sum |
| 15 | Container With Most Water | Medium | Two Pointer | Move the shorter side, greedy proof |
| 16 | Trapping Rain Water | Hard | Two Pointer | Water at i = min(max_left, max_right) - height[i] |
| 17 | 3Sum | Medium | Two Pointer | Sort, then fix one, two-pointer on the rest |

---

### Linked List (6 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 18 | Reverse Linked List | Easy | Linked List | Iterative: prev→curr→next, return prev |
| 19 | Merge Two Sorted Lists | Easy | Linked List | Dummy head, pick smaller node each step |
| 20 | Linked List Cycle | Easy | Floyd's Cycle | Slow + fast pointer, if they meet → cycle |
| 21 | Remove Nth Node From End of List | Medium | Two Pointer | First pointer = second pointer + n offset |
| 22 | Middle of the Linked List | Easy | Two Pointer | Slow moves 1x, fast moves 2x, stop when fast ends |
| 23 | Merge Sorted Array | Easy | Array | Start from back to avoid shifting |

---

### Queue / Stack (4 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 24 | Backspace String Compare | Easy | Stack (or Two Pointer) | Compare from back, skip if # is seen |
| 25 | Number of Islands | Medium | BFS/DFS | Flood fill on 1s, count distinct components |
| 26 | Clone Graph | Medium | BFS/DFS | Map original → copy, BFS with visited dict |
| 27 | Word Search | Medium | DFS/Backtracking | Backtrack from each cell, mark visited |

---

### Tree / Trie (7 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 28 | Maximum Depth of Binary Tree | Easy | Tree/DFS | Height = 1 + max(left, right) |
| 29 | Binary Tree Right Side View | Medium | BFS/Tree | Level order, take rightmost node each level |
| 30 | Count Good Nodes in Binary Tree | Medium | DFS/Tree | Good node if path max ≥ node.val |
| 31 | Validate Binary Search Tree | Medium | BST/DFS | Track min/max bounds per subtree |
| 32 | Invert Binary Tree | Easy | Tree/DFS | Swap left and right children recursively |
| 33 | Construct Binary Tree from Preorder and Inorder | Medium | Tree/Recursion | First preorder = root, find in inorder, recurse |
| 34 | Lowest Common Ancestor of a Binary Search Tree | Easy | BST | If p and q are on opposite sides, root is LCA |

---

### Graph / BFS / DFS (7 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 35 | Number of Connected Components | Medium | Union Find/BFS | If graph has n nodes and n-1 edges with no cycle → tree |
| 36 | Rotting Oranges | Medium | BFS | Multi-source BFS, start from all rotten, track time |
| 37 | Course Schedule | Medium | Topological Sort | If DAG has cycle → can't complete all courses |
| 38 | Course Schedule II | Medium | Topological Sort | Kahn's algorithm, return order of completion |
| 39 | Clone Graph | Medium | BFS/DFS | Map original→clone, BFS with queue |
| 40 | Word Ladder | Hard | BFS | Transform one word at a time, shortest path |
| 41 | Number of Islands | Medium | BFS/DFS | Flood fill, 4-directional, mark visited |

---

### Dynamic Programming (10 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 42 | Climbing Stairs | Easy | 1D DP | Fibonacci: ways[n] = ways[n-1] + ways[n-2] |
| 43 | Coin Change | Medium | BFS/DP | BFS on amount (graph of states), or DP bottom-up |
| 44 | Longest Increasing Subsequence | Medium | 1D DP | Binary search version: O(n log n), or O(n²) DP |
| 45 | Longest Common Subsequence | Medium | 2D DP | Table, if chars match → diagonal, else max of bottom/right |
| 46 | Word Break | Medium | 1D DP | dp[i] = can reach i, check if substring i..j in dict |
| 47 | House Robber | Medium | 1D DP | rob[i] = max(rob[i-1], rob[i-2] + nums[i]) |
| 48 | House Robber II | Medium | 1D DP | Rob houses 0..n-2 OR 1..n-1, take max |
| 49 | Decode Ways | Medium | 1D DP | Like stair climb, but invalid 2-digit combos exist |
| 50 | Unique Paths | Easy | 2D DP | Grid paths: dp[i][j] = dp[i-1][j] + dp[i][j-1] |
| 51 | Jump Game | Medium | Greedy/DP | Greedy: can reach if max_reach >= i |

---

### Binary Search (5 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 52 | Binary Search | Easy | Binary Search | while lo <= hi, mid = (lo+hi)//2 |
| 53 | Search in Rotated Array | Medium | Binary Search | Check which half is sorted, decide |
| 54 | Find Minimum in Rotated Sorted Array | Medium | Binary Search | If mid > hi → min in right half |
| 55 | Find Peak Element | Medium | Binary Search | If neighbors are smaller → peak found |
| 56 | Find First and Last Position | Medium | Binary Search | Find leftmost, then rightmost (two binary searches) |

---

### Recursion / Backtracking (4 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 57 | Generate Parentheses | Medium | Backtracking | Open count ≤ n, close count ≤ open, add until full |
| 58 | Letter Combinations of a Phone Number | Medium | Backtracking | Map digits to letters, combine all |
| 59 | Subsets | Medium | Backtracking/Bitmask | For each mask, include nums[i] if bit i set |
| 60 | Subsets II | Medium | Backtracking | Sort first, skip duplicates at same level |

---

### Advanced Data Structures (5 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 61 | Min Stack | Easy | Stack | Two stacks: one for values, one for min tracking |
| 62 | Implement Trie | Medium | Trie | Node with children dict + is_end flag |
| 63 | Serialize and Deserialize Binary Tree | Hard | Tree/BFS | BFS level order, use None for nulls |
| 64 | Binary Search Tree Iterator | Medium | BST/Stack | In-order without recursion, use stack |
| 65 | LRU Cache | Medium | HashMap + Doubly Linked List | O(1) get and put via OrderedDict |

---

### Greedy (4 problems)

| # | Problem | Difficulty | Pattern | Key Insight |
|---|---------|-----------|---------|-------------|
| 66 | Jump Game | Medium | Greedy | Keep track of max reach, if max reach >= last → can |
| 67 | Jump Game II | Hard | Greedy | BFS-like: count jumps, expand range each step |
| 68 | Gas Station | Medium | Greedy | If total gas < total cost → can't complete circuit |
| 69 | Task Scheduler | Medium | Greedy | Max frequency first, idle slots = max(available - slots) |

---

### Summary Checklist

```
Easy Problems (40):
[ ] 1. Two Sum
[ ] 2. Contains Duplicate
[ ] 3. Maximum Energy (Kadane)
[ ] 4. Best Time to Buy/Sell Stock
[ ] 5. Valid Anagram
[ ] 6. Valid Parentheses
[ ] 7. Reverse Linked List
[ ] 8. Merge Two Sorted Lists
[ ] 9. Linked List Cycle
[ ] 10. Middle of the Linked List
[ ] 11. Merge Sorted Array
[ ] 12. Backspace String Compare
[ ] 13. Maximum Depth of Binary Tree
[ ] 14. Invert Binary Tree
[ ] 15. LCA of BST
[ ] 16. Climbing Stairs
[ ] 17. Unique Paths
[ ] 18. Binary Search
[ ] 19. Valid Palindrome
[ ] 20. Two Sum II (sorted)
[ ] 21. Number of Islands
[ ] 22. Valid Palindrome II
[ ] 23. Longest Common Prefix
[ ] 24. Contains Duplicate II
[ ] 25. Majority Element
[ ] 26. Rotate Array
[ ] 27. Pascal's Triangle
[ ] 28. Reverse Words in a String
[ ] 29. Move Zeroes
[ ] 30. Word Pattern
[ ] 31. Sum of Two Integers (bit)
[ ] 32. Reverse Bits
[ ] 33. Number of 1 Bits
[ ] 34. Hamming Distance
[ ] 35. Power of Two
[ ] 36. Missing Number
[ ] 37. Reverse Linked List II
[ ] 38. Rotate List
[ ] 39. Find the Duplicate Number
[ ] 40. Linked List Cycle II

Medium Problems (26):
[ ] 41. Longest Substring Without Repeating
[ ] 42. Longest Repeating Character Replacement
[ ] 43. Product of Array Except Self
[ ] 44. Find All Anagrams
[ ] 45. Search in Rotated Array
[ ] 46. String Encode/Decode
[ ] 47. Container With Most Water
[ ] 48. Trapping Rain Water
[ ] 49. 3Sum
[ ] 50. Remove Nth Node From End
[ ] 51. Reorder List
[ ] 52. Set Matrix Zeroes
[ ] 53. Spiral Matrix
[ ] 54. Jump Game
[ ] 55. Merge Intervals
[ ] 56. Insert Interval
[ ] 57. 3Sum Closest
[ ] 58. Next Permutation
[ ] 59. Subsets
[ ] 60. Subsets II
[ ] 61. Permutations
[ ] 62. Permutations II
[ ] 63. Combination Sum
[ ] 64. Combination Sum II
[ ] 65. Word Search
[ ] 66. Decode Ways

Hard Problems (9):
[ ] 67. Trapping Rain Water (hard version)
[ ] 68. Largest Rectangle in Histogram
[ ] 69. Binary Tree Maximum Path Sum
[ ] 70. Word Ladder
[ ] 71. Word Search II
[ ] 72. Median of Two Sorted Arrays
[ ] 73. Serialize/Deserialize Binary Tree
[ ] 74. Binary Tree Cameras
[ ] 75. Shortest Path in Binary Matrix
```

---

## Pattern → NeetCode Problem Mapping

Use this when you need to practice a specific pattern:

```
Two Pointer        → #13, #14, #15, #16, #17
Sliding Window     → #4, #5, #10, #44
Hash Map           → #1, #2, #7, #45
Binary Search      → #52, #53, #54, #55, #56
Stack              → #8, #24
Linked List        → #18, #19, #20, #21, #22, #23, #37, #38
Tree/DFS           → #28, #29, #30, #31, #32, #33, #34
Graph/BFS/DFS      → #25, #26, #27, #35, #36, #37, #38, #40, #41
Dynamic Programming → #42, #43, #44, #45, #46, #47, #48, #49, #50, #51
Backtracking       → #57, #58, #59, #60, #62, #63, #65
Greedy             → #66, #67, #68, #69
Trie               → #62
Topological Sort   → #37, #38
```

---

## Difficulty Progression (6-Week Sprint)

```
Week 1: Easy only (start with #1-15)
Week 2: Easy only (continue #16-30)
Week 3: Easy + Medium (cover two-pointer, sliding window, hashmap mediums)
Week 4: Medium focus (DP, tree, graph Mediums)
Week 5: Medium + Hard (the 9 hard problems)
Week 6: Review weak areas, redo problems you marked for review
```

---

## When Stuck

If you can't solve within 25 min:

1. **Brute force first** — always. Describe the O(n²) approach before optimizing.
2. **Say what pattern it looks like** — "This feels like a two-pointer problem" shows thinking.
3. **Ask a question**: "Would it help to sort the input first?" — interviewer confirms.
4. **If completely stuck at 20 min**: "Can I see a hint?" — they give one, you recover.
5. **After the problem**: go to the Stage 3 module for that pattern and review.