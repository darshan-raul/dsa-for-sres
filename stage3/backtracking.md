# Backtracking — Exploring All Possibilities

Backtracking is a systematic way to search through all possible configurations of a solution space. It builds candidates incrementally and abandons ("backtracks") a candidate as soon as it determines that the candidate cannot lead to a valid solution.

Think of it as DFS through a decision tree where at each node we make a choice, explore all consequences of that choice, and if we reach a dead end, undo the choice and try the next option.

## 1. Backtracking Concept — Explore/Choose/Unwind

**The three phases of backtracking:**

1. **Explore (or Choose):** At each decision point, we make a choice from available options. We "choose" one option to pursue.

2. **Recurse:** We recursively explore the consequences of that choice, diving deeper into the decision tree.

3. **Unwind (or Un-choose):** After exploring a path (whether it succeeded or failed), we undo the choice — reverting to the state before we made it — so we can try the next option.

```python
def backtrack(state):
    if is_goal(state):
        record_solution(state)
        return

    for option in available_choices(state):
        # Choose this option
        make_choice(state, option)

        # Explore deeper
        if is_valid_partial(state):
            backtrack(state)

        # Undo the choice (backtrack)
        undo_choice(state, option)
```

**State representation matters.** Good state representation makes the explore/undo cycle cheap.

**Pruning:** If we can detect that a partial state cannot lead to any solution, we skip exploring further. This dramatically improves performance.

**Example: 4-queens (simplified to understand the pattern)**

```
Decision tree at each level:
  Level 0: Place queen in row 0, column?
    → Try col 0, col 1, col 2, col 3
  Level 1: Place queen in row 1, column?
    → Try columns that don't conflict with row 0 queen
  ...

When we find a conflict, we backtrack and try the next column.
```

---

## 2. Subsets — Generate All Subsets

**Problem:** Given an integer array `nums` of unique elements, return all possible subsets (the power set).

**Key insight:** Each element is either in the subset or not — 2^n subsets total. We can build subsets incrementally by deciding "include nums[i] or not" at each step.

**Approach 1: Building subsets iteratively**

```python
def subsets(nums):
    """
    Generate all subsets using iterative building.
    Start with empty subset, for each number,
    add it to all existing subsets.
    """
    result = [[]]  # Start with empty set

    for num in nums:
        # For each existing subset, create a new one with num added
        new_subsets = []
        for subset in result:
            new_subsets.append(subset + [num])
        result.extend(new_subsets)

    return result
```

**Approach 2: Backtracking**

```python
def subsets(nums):
    """
    Generate all subsets using backtracking.
    At each index, we decide: include nums[i] or not.
    """
    result = []
    path = []

    def backtrack(start):
        # Every path is a valid subset
        result.append(list(path))

        for i in range(start, len(nums)):
            # Choose nums[i]
            path.append(nums[i])

            # Explore with nums[i] included
            backtrack(i + 1)

            # Undo: remove nums[i]
            path.pop()

    backtrack(0)
    return result
```

**Trace:**

```
nums = [1, 2, 3]

backtrack(0):
  result.append([]) → []
  for i=0:
    choose 1 → path=[1]
    backtrack(1):
      result.append([1]) → [[], [1]]
      for i=1:
        choose 2 → path=[1,2]
        backtrack(2):
          result.append([1,2]) → [[], [1], [1,2]]
          for i=2:
            choose 3 → path=[1,2,3]
            backtrack(3):
              result.append([1,2,3]) → [[], [1], [1,2], [1,2,3]]
              for i=3: no options, return
            unchoose 3 → path=[1,2]
        unchoose 2 → path=[1]
      unchoose 2 (done with i=1 loop)
      for i=2:
        choose 3 → path=[1,3]
        backtrack(3):
          result.append([1,3]) → [[], [1], [1,2], [1,2,3], [1,3]]
          ...
        unchoose 3
    unchoose 1 → path=[]
    for i=1:
      choose 2 → path=[2]
      ...
    unchoose 2
    for i=2:
      choose 3 → path=[3]
      ...

Final: [[], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]]
```

**Time complexity:** O(n × 2^n) — we generate 2^n subsets, each taking O(n) to copy.
**Space complexity:** O(n) for recursion depth + O(n) for current path.

**Why backtracking over iterative?**
- Backtracking naturally handles "include/exclude" decisions
- Easier to add pruning conditions for variants
- More intuitive for problems where we need to track which elements we've used

---

## 3. Subsets II — With Duplicates

**Problem:** Given an integer array `nums` that may contain duplicates, return all possible subsets without duplicates.

**Key insight:** If we sort the array first, duplicates are adjacent. When we're at index `i`, if we've already tried `nums[i]` and it equals `nums[i-1]`, we skip trying it again at this level — because any subset that includes `nums[i]` would be the same as one we already generated when we processed `nums[i-1]`.

**This is the "skip duplicates" trick:**

```python
def subsets_with_duplicates(nums):
    """
    Generate all subsets when nums may contain duplicates.
    Sort first, then skip consecutive duplicates at each level.
    """
    nums.sort()
    result = []
    path = []

    def backtrack(start):
        result.append(list(path))

        for i in range(start, len(nums)):
            # Skip duplicates: if this num is same as previous,
            # and we haven't tried it at this level yet, skip
            if i > start and nums[i] == nums[i - 1]:
                continue

            path.append(nums[i])
            backtrack(i + 1)
            path.pop()

    backtrack(0)
    return result
```

**Trace:**

```
nums = [1, 2, 2]

backtrack(0):
  result.append([]) → [[]]
  for i=0:
    choose 1 → path=[1]
    backtrack(1):
      result.append([1]) → [[], [1]]
      for i=1:
        choose nums[1]=2 → path=[1,2]
        backtrack(2):
          result.append([1,2]) → [[], [1], [1,2]]
          for i=2:
            choose nums[2]=2 → path=[1,2,2]
            backtrack(3):
              result.append([1,2,2]) → [[], [1], [1,2], [1,2,2]]
            unchoose 2
        unchoose 2
        # i=2: nums[2]=2, nums[2]==nums[1], i>start(1)? YES, skip!
    unchoose 1
    for i=1:
      # nums[1]=2, start=0, i>start? NO (1>0 is true but condition is i>start AND same)
      # Wait: i=1 > start=0 is True, but check nums[i]==nums[i-1] → 2==? nums[0]=1 → False
      # So we process i=1
      choose 2 → path=[2]
      backtrack(2):
        result.append([2]) → [[], [1], [1,2], [1,2,2], [2]]
        for i=2:
          # nums[2]=2, nums[2]==nums[1]? YES, i>start(2)? NO (2>2 is False)
          # Actually: i=2, start=2, i>start? No (2 is not > 2)
          # So we DON'T skip, we process
          choose 2 → path=[2,2]
          backtrack(3):
            result.append([2,2])
          unchoose 2
      unchoose 2
    for i=2:
      # nums[2]=2, i>start(0)? YES, nums[2]==nums[1]? YES → SKIP
      continue

Final: [[], [1], [1,2], [1,2,2], [2], [2,2]]
```

**Sorted output:** [[], [1], [1,2], [1,2,2], [2], [2,2]]

**The duplicate skip condition `if i > start and nums[i] == nums[i-1]`:**
- `i > start`: Ensures we're not at the first option at this recursion level (first option is always allowed)
- `nums[i] == nums[i-1]`: Ensures we're skipping a duplicate of the previous number

**Why check `i > start` and not just `i > 0`?**
- At recursion level `start`, the first candidate is `nums[start]`
- If `nums[start+1] == nums[start]`, we skip it
- But `i > start` correctly identifies "not the first candidate at this level"

---

## 4. Permutations — Generate All Permutations

**Problem:** Given an array `nums` of distinct integers, return all possible permutations.

**Key insight:** We build permutations by placing each number in each position. At each step, we pick an unused number.

**Approach: Backtracking with used array**

```python
def permute(nums):
    """
    Generate all permutations of nums.
    Track which elements are used to avoid placing twice.
    """
    result = []
    path = []
    used = [False] * len(nums)

    def backtrack():
        if len(path) == len(nums):
            result.append(list(path))
            return

        for i in range(len(nums)):
            if used[i]:
                continue

            # Choose nums[i]
            used[i] = True
            path.append(nums[i])

            # Explore deeper
            backtrack()

            # Undo: remove nums[i], mark as unused
            path.pop()
            used[i] = False

    backtrack()
    return result
```

**Trace:**

```
nums = [1, 2, 3]

backtrack(path=[], used=[F,F,F]):
  len(path)=0 < 3
  i=0, used[0]=F:
    choose 1 → used=[T,F,F], path=[1]
    backtrack(path=[1], used=[T,F,F]):
      len(path)=1 < 3
      i=0 used[0]=T skip
      i=1 used[1]=F:
        choose 2 → used=[T,T,F], path=[1,2]
        backtrack(path=[1,2], used=[T,T,F]):
          len(path)=2 < 3
          i=0 T, i=1 T, i=2 F:
            choose 3 → used=[T,T,T], path=[1,2,3]
            backtrack(path=[1,2,3], used=[T,T,T]):
              len(path)=3 == 3 → result.append([1,2,3])
            unchoose 3 → path=[1,2], used=[T,T,F]
        unchoose 2 → path=[1], used=[T,F,F]
      i=2 used[2]=F:
        choose 3 → used=[T,F,T], path=[1,3]
        backtrack(path=[1,3], ...):
          ... produces [1,3,2]
        unchoose 3 → path=[1], used=[T,F,F]
    unchoose 1 → path=[], used=[F,F,F]
  i=1:
    choose 2 → ...
    (produces [2,1,3], [2,3,1])
  i=2:
    choose 3 → ...
    (produces [3,1,2], [3,2,1])

Final: [[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]]
```

**Time complexity:** O(n! × n) — n! permutations, each takes O(n) to copy into result.
**Space complexity:** O(n) for recursion depth + O(n) for used array.

**Alternative: In-place swap (no used array)**

```python
def permute_inplace(nums):
    result = []

    def backtrack(start):
        if start == len(nums):
            result.append(list(nums))
            return

        for i in range(start, len(nums)):
            # Swap to put nums[i] at position start
            nums[start], nums[i] = nums[i], nums[start]

            # Recurse for the rest
            backtrack(start + 1)

            # Swap back (backtrack)
            nums[start], nums[i] = nums[i], nums[start]

    backtrack(0)
    return result
```

**When to use which approach?**
- Used array: More explicit, easier to add pruning
- In-place swap: Less memory, natural for permutation problems

---

## 5. Permutations II — With Duplicates

**Problem:** Given an array `nums` that may contain duplicates, return all possible unique permutations.

**Key insight:** Sort first. When we're at position `start`, if we've already placed `nums[i]` at this position and `nums[i]` equals `nums[i-1]`, we skip — because trying `nums[i]` first would generate the same set of permutations as trying `nums[i-1]` first.

**This is the "skip already-used value at this level" trick:**

```python
def permute_unique(nums):
    """
    Generate all unique permutations when nums may have duplicates.
    Sort first. At each position, skip duplicate values.
    """
    nums.sort()
    result = []
    path = []

    def backtrack(used):
        if len(path) == len(nums):
            result.append(list(path))
            return

        for i in range(len(nums)):
            # Skip if already used
            if used[i]:
                continue

            # Skip duplicates: if this value equals previous element
            # and previous element is not used at this level, skip
            if i > 0 and nums[i] == nums[i - 1] and not used[i - 1]:
                continue

            # Choose
            used[i] = True
            path.append(nums[i])

            # Explore
            backtrack(used)

            # Undo
            path.pop()
            used[i] = False

    backtrack([False] * len(nums))
    return result
```

**The duplicate skip condition `i > 0 and nums[i] == nums[i-1] and not used[i-1]`:**

Consider `[1, 1, 2]`:
- At level 0, we're trying to place something at position 0.
- `i=0`: choose nums[0]=1 (used[0]=F)
- `i=1`: nums[1]=1 == nums[0], and `not used[0]` is False (used[0]=T) → don't skip
- So we can choose nums[1]=1 even though it equals nums[0]

Wait, that's not right for permutations. Let me think more carefully.

**Correct understanding:** The condition `not used[i-1]` handles the case where we're at a new recursion level and the previous identical element has already been placed (used). If `used[i-1]` is False, it means we haven't placed `nums[i-1]` yet at this level, so choosing `nums[i]` would be a duplicate of what we're about to try.

Actually, a simpler way to think about it:

```python
def permute_unique(nums):
    nums.sort()
    result = []
    path = []

    def backtrack(used):
        if len(path) == len(nums):
            result.append(list(path))
            return

        prev = None  # Track previous value tried at this level
        for i in range(len(nums)):
            if used[i]:
                continue
            if prev is not None and nums[i] == prev:
                continue

            used[i] = True
            path.append(nums[i])
            backtrack(used)
            path.pop()
            used[i] = False
            prev = nums[i]

    backtrack([False] * len(nums))
    return result
```

**Trace with this approach:**

```
nums = [1, 1, 2], sorted

backtrack(used=[F,F,F], prev=None):
  path=[], len=0<3
  i=0, used[0]=F, prev=None:
    choose 0 → used=[T,F,F], path=[1], prev=None→nums[0]=1
    backtrack(used=[T,F,F], prev=None):
      path=[1], len=1<3
      i=0 used=T skip
      i=1 used[1]=F, prev=None:
        choose 1 → used=[T,T,F], path=[1,1], prev=None→nums[1]=1
        backtrack(used=[T,T,F], prev=None):
          path=[1,1], len=2<3
          i=0 T, i=1 T, i=2 F, prev=None:
            choose 2 → used=[T,T,T], path=[1,1,2]
            backtrack: len=3 → result.append([1,1,2])
            unchoose 2 → path=[1,1], used=[T,T,F]
          prev=2
        unchoose 1 → path=[1], used=[T,F,F], prev=1
        i=2 used[2]=F, nums[2]=2 != 1 (prev=1), don't skip:
          choose 2 → path=[1,2], used=[T,F,T]
          backtrack → result [1,2,1]
          unchoose 2 → path=[1], prev=2
      prev=1 (from i=1 after returning)
    unchoose 0 → path=[], used=[F,F,F], prev=1
    i=1 (at root level):
      used[1]=F, prev=1, nums[1]=1 == prev=1 → SKIP!
      # This prevents choosing nums[1]=1 at root when nums[0]=1 was already tried
    i=2 used[2]=F, nums[2]=2 != prev=1 → choose 2
    ... produces remaining permutations
```

**Actually a cleaner way: standard used-array with sort and skip same value consecutively tried:**

```python
def permute_unique(nums):
    nums.sort()
    result = []

    def backtrack(path, used):
        if len(path) == len(nums):
            result.append(list(path))
            return

        for i in range(len(nums)):
            if used[i]:
                continue
            # Skip if same as previous and previous was not used
            # (meaning we've already backtrack from trying prev at this level)
            if i > 0 and nums[i] == nums[i-1] and not used[i-1]:
                continue

            used[i] = True
            path.append(nums[i])
            backtrack(path, used)
            path.pop()
            used[i] = False

    backtrack([], [False] * len(nums))
    return result
```

The condition `not used[i-1]` is True when `nums[i-1]` was already tried and backtracked (so it's False now). This means if we're at position `i` and `nums[i] == nums[i-1]` and `used[i-1]` is False, then we skip. Why? Because `nums[i-1]` was the previous choice, we've undone it, and it's the same value — we shouldn't try it again.

Actually, let me trace this more carefully with `[1,1]`:

```
nums = [1,1], sorted

backtrack(path=[], used=[F,F]):
  i=0: used[0]=F, i>0? NO, don't skip → choose 0, used=[T,F], path=[1]
  backtrack(path=[1], used=[T,F]):
    len=1<2
    i=0: used[0]=T skip
    i=1: used[1]=F, i>0? YES, nums[1]==nums[0]? YES, not used[0]? NO (used[0]=T)
         → don't skip! Choose 1 → path=[1,1], used=[T,T]
    backtrack: len=2 → result=[1,1]
    unchoose 1 → path=[1], used=[T,F], prev for this level = 1
  unchoose 0 → path=[], used=[F,F], prev for root level = 1
  i=1 at root: used[1]=F, i>0? YES, nums[1]==nums[0]? YES, not used[0]? YES (used[0]=F)
               → SKIP!

So we only get [1,1] once. Correct!
```

**Without the `not used[i-1]` condition:** We'd skip i=1 because `i>0 and nums[1]==nums[0]`, but at that point `used[0]` is False (we already backtracked), so we'd incorrectly skip generating `[1,1]` a second time. But wait, we only want it once...

The logic is: at a given recursion level, we should not pick `nums[i]` if `nums[i] == nums[i-1]` and `used[i-1]` is False. This means: if the previous element with the same value was already processed at this level (either by choosing it or by being skipped), then we skip. If the previous element is still in use (we chose it and haven't backtracked), we don't skip.

Wait, I think the confusion is in what level we're at. Let me think again.

At recursion level for position `len(path)`:
- We iterate through indices `i` from 0 to n-1
- We skip if: `i > 0 and nums[i] == nums[i-1] and not used[i-1]`
- `used[i-1]` being False means we've already processed index `i-1` in this level's loop

So for root level with path=[], i=0 is always chosen. Then i=1, if nums[1]==nums[0] and used[0] is False (we already processed i=0 and backtracked from it), we skip i=1. This prevents the second 1 from being the first element.

But if we chose i=0 and are deeper in recursion, at the next level, when we look at i=1, used[0] is True, so we don't skip, allowing the second 1 to be placed after the first.

This works correctly.

---

## 6. Combination Sum

**Problem:** Given an array `candidates` (distinct positive integers) and a target, find all unique combinations where candidates sum to target. Each candidate may be used multiple times in the combination.

**Key insight:** This is a subset problem where we decide to include each candidate 0 or more times. We sort and use backtracking, trying candidates in sorted order to avoid duplicates.

```python
def combination_sum(candidates, target):
    """
    Find all unique combinations that sum to target.
    Candidates may be used multiple times.
    Results are returned as list of lists.
    """
    candidates.sort()
    result = []

    def backtrack(start, remaining, path):
        if remaining == 0:
            result.append(list(path))
            return
        if remaining < 0:
            return

        for i in range(start, len(candidates)):
            # If candidate is too large, remaining will be negative
            # Since sorted, all subsequent candidates are also too large
            # But we can't break early because later numbers might not be smaller
            # Actually since candidates are positive, if candidates[i] > remaining,
            # remaining - candidates[i] < 0, so we should skip or break
            # Break works because array is sorted
            if candidates[i] > remaining:
                break

            path.append(candidates[i])
            # Allow reuse of same candidate: i not i+1
            backtrack(i, remaining - candidates[i], path)
            path.pop()

    backtrack(0, target, [])
    return result
```

**Trace:**

```
candidates = [2, 3, 6, 7], target = 7

backtrack(0, 7, []):
  i=0, candidates[0]=2 <= 7:
    choose 2 → path=[2]
    backtrack(0, 5, [2]):
      i=0, candidates[0]=2 <= 5:
        choose 2 → path=[2,2]
        backtrack(0, 3, [2,2]):
          i=0, candidates[0]=2 <= 3:
            choose 2 → path=[2,2,2]
            backtrack(0, 1, [2,2,2]):
              i=0, candidates[0]=2 > 1 → skip (not break, because we might have smaller later? No, sorted)
              i=1, candidates[1]=3 > 1 → skip
              No valid path
            unchoose 2 → path=[2,2]
          i=1, candidates[1]=3 > 3? NO (3<=3):
            choose 3 → path=[2,2,3]
            backtrack(1, 0, [2,2,3]):
              remaining=0 → result.append([2,2,3])
            unchoose 3 → path=[2,2]
          i=2, candidates[2]=6 > 3 → break (since sorted, all remaining > remaining)
        unchoose 2 → path=[2]
      i=1, candidates[1]=3 <= 5:
        choose 3 → path=[2,3]
        backtrack(1, 2, [2,3]):
          i=1, candidates[1]=3 > 2 → break
        unchoose 3 → path=[2]
      i=2, candidates[2]=6 > 5 → break
    unchoose 2 → path=[]
  i=1, candidates[1]=3 <= 7:
    choose 3 → path=[3]
    backtrack(1, 4, [3]):
      i=1, candidates[1]=3 <= 4:
        choose 3 → path=[3,3]
        backtrack(1, 1, [3,3]):
          ... same issue, no solution
        unchoose 3 → path=[3]
      i=2, candidates[2]=6 > 4 → break
    unchoose 3 → path=[]
  i=2, candidates[2]=6 <= 7:
    choose 6 → path=[6]
    backtrack(2, 1, [6]):
      candidates[3]=7 > 1 → break
    unchoose 6 → path=[]
  i=3, candidates[3]=7 <= 7:
    choose 7 → path=[7]
    backtrack(3, 0, [7]):
      remaining=0 → result.append([7])

Result: [[2,2,3], [7]]
```

**Time complexity:** In the worst case (all combinations valid), we explore O(k) paths where k is number of combinations. Each path takes O(n) to build. Actually: O(N^target) worst case, but usually much less with pruning.

**Space complexity:** O(m) recursion depth where m is maximum number of elements that sum to target.

**Key difference from subsets:** We can reuse elements (pass `i` not `i+1` to backtrack), and we prune when remaining becomes negative or candidate is too large.

**Combination Sum II variant:** Each number can only be used once, and candidates may have duplicates. The solution is similar but with `i+1` instead of `i` and the duplicate-skip logic from Subsets II.

---

## 7. N-Queens — The Canonical Hard Problem

**Problem:** Place n queens on an n×n chessboard so no two queens threaten each other. Return all valid board configurations.

**Queen threats:** Queens attack along rows, columns, and diagonals. So no two queens can share:
- Same row
- Same column
- Same diagonal (both main and anti-diagonal)

**Key insight:** We place queens row by row. At row `r`, we try each column and only place a queen if it doesn't conflict with previously placed queens.

**Board representation:** A board state can be represented as a list where `board[row] = col` of the queen in that row.

```python
def solve_n_queens(n):
    """
    Solve the n-queens problem.
    Returns all valid board configurations.
    """
    result = []

    def is_valid(board, row, col):
        """Check if placing queen at (row, col) is valid."""
        for prev_row in range(row):
            prev_col = board[prev_row]

            # Same column
            if prev_col == col:
                return False

            # Same diagonal: |row - prev_row| == |col - prev_col|
            if abs(row - prev_row) == abs(col - prev_col):
                return False

        return True

    def backtrack(board, row):
        if row == n:
            # Valid solution
            result.append(list(board))
            return

        for col in range(n):
            if is_valid(board, row, col):
                board.append(col)
                backtrack(board, row + 1)
                board.pop()

    backtrack([], 0)
    return result


def format_boards(n, solutions):
    """Convert board representations to visual strings."""
    boards = []
    for sol in solutions:
        board_strs = []
        for row in range(n):
            line = ['.'] * n
            line[sol[row]] = 'Q'
            board_strs.append(''.join(line))
        boards.append(board_strs)
    return boards
```

**Trace for n=4:**

```
backtrack(board=[], row=0):
  Try col=0:
    is_valid([], 0, 0) → True
    board.append(0) → board=[0]
    backtrack(board=[0], row=1):
      Try col=0:
        is_valid([0], 1, 0) → False (same col)
      Try col=1:
        is_valid([0], 1, 1) → False (diagonal: |1-0|=1, |1-0|=1)
      Try col=2:
        is_valid([0], 1, 2) → True (no conflict)
        board.append(2) → board=[0,2]
        backtrack(board=[0,2], row=2):
          Try col=0:
            is_valid([0,2], 2, 0) → True (no same col or diag)
            board.append(0) → board=[0,2,0]
            backtrack(board=[0,2,0], row=3):
              Try col=0:
                is_valid([0,2,0], 3, 0) → False (same col with row 0)
              Try col=1:
                is_valid([0,2,0], 3, 1) → |3-2|=1, |1-0|=1 → False (diag with row 2)
              Try col=2:
                is_valid([0,2,0], 3, 2) → |3-2|=1, |2-0|=2 → True? No, row 0 col 0 has |3-0|=3, |2-0|=2 → Not same diag
                Wait: row 0 col 0, row 2 col 2: |3-0|=3, |2-0|=2 → Not same
                row 1 col 2: |3-1|=2, |2-2|=0 → Same! row 1 has queen at col 2
                So is_valid returns False
              Try col=3:
                is_valid([0,2,0], 3, 3) → |3-0|=3, |3-0|=3 → diag with row 0
                False
              No valid column for row 3 → backtrack
            board.pop() → board=[0,2]
          Try col=1:
            is_valid([0,2], 2, 1) → True
            board.append(1) → board=[0,2,1]
            backtrack(board=[0,2,1], row=3):
              Try col=0: |3-0|=3, |0-0|=0? Wait row 0 col 0, row 3 col 0 → |3-0|=3, same col 0? No. But row 1 col 2, row 3 col 0: |3-1|=2, |0-2|=2 → Diagonal! False
              Try col=1: row 0 col 0, row 3 col 1: |3-0|=3, |1-0|=1. Row 1 col 2, row 3 col 1: |3-1|=2, |1-2|=1 → Not same diag. Same col? No. Row 2 col 1, row 3 col 1: same col! False
              Try col=2: same col as row 1, False
              Try col=3: valid! board=[0,2,1,3] → solution found
            board.pop()
          Try col=2: is_valid([0,2], 2, 2) → same col as row 1, False
          Try col=3: is_valid([0,2], 2, 3) → valid
            board=[0,2,3], backtrack row=3, try all cols, none valid → backtrack
        board.pop() → board=[0]
      Try col=3:
        is_valid([0], 1, 3) → True
        board.append(3) → board=[0,3]
        backtrack(board=[0,3], row=2):
          Try col=1: valid, board=[0,3,1]
          backtrack row=3: try col=2 valid! board=[0,3,1,2] → solution
        board.pop()
    board.pop() → board=[]
  Try col=1:
    is_valid([], 0, 1) → True
    board=[1]
    backtrack row=1: try cols 0,2,3...
      col=2: valid, board=[1,2]
      backtrack row=2: try cols 0,3...
        col=0: valid, board=[1,2,0]
        backtrack row=3: try col=3 valid! board=[1,2,0,3] → solution
      col=3: valid, board=[1,2,3]
      backtrack row=3: try col=0,1... none valid → backtrack
    board.pop()
  Try col=2, col=3 etc...

Solutions: [[1,3,0,2], [2,0,3,1]] for n=4
```

**Visual representation:**

```
Solution 1 [1,3,0,2]:
Row 0: . . Q .
Row 1: . . . Q
Row 2: Q . . .
Row 3: . Q . .

Solution 2 [2,0,3,1]:
Row 0: . Q . .
Row 1: . . . Q
Row 2: . . Q .
Row 3: Q . . .
```

**Time complexity:** O(n!) — worst case we try n positions at row 0, n-1 at row 1, etc.
**Space complexity:** O(n) for recursion depth and board.

**Optimizations:**
- Use bitmasks for cols, diag1, diag2 to check validity in O(1)
- Track attacked positions incrementally

**Bitmask optimization:**

```python
def solve_n_queens_bitmask(n):
    result = []

    def backtrack(row, cols, diag1, diag2, board):
        if row == n:
            result.append(list(board))
            return

        available = ((1 << n) - 1) & ~(cols | diag1 | diag2)
        while available:
            col = available & -available  # Rightmost set bit
            available -= col

            bit_index = (col.bit_length() - 1)
            board.append(bit_index)

            backtrack(
                row + 1,
                cols | col,
                (diag1 | col) << 1,
                (diag2 | col) >> 1,
                board
            )
            board.pop()

    backtrack(0, 0, 0, 0, [])
    return result
```

**How bitmask works:**
- `cols` has 1s where columns are occupied
- `diag1` (/) has 1s where / diagonals are occupied
- `diag2` (\) has 1s where \ diagonals are occupied
- `available` bits are positions not under attack
- `col & -col` extracts the rightmost 1 bit (lowest set bit)
- `diag1 << 1` and `diag2 >> 1` shift the diagonals as we go to next row

---

## 8. DevOps Angle — Config Combinations, IaC Generation

### Config Combination Problems

In DevOps, we often need to test all combinations of configuration options — different cloud providers, regions, instance types, etc.

**Generating test matrix for configurations:**

```python
def generate_config_combinations(config_options):
    """
    Generate all combinations of config options.
    Each config_option is a list of possible values.

    Example:
      config_options = {
          'region': ['us-east-1', 'us-west-2', 'eu-west-1'],
          'instance_type': ['t2.micro', 't2.medium'],
          'storage': ['gp2', 'gp3']
      }
    """
    keys = list(config_options.keys())
    result = []

    def backtrack(index, current):
        if index == len(keys):
            result.append(dict(current))
            return

        key = keys[index]
        for value in config_options[key]:
            current[key] = value
            backtrack(index + 1, current)
            del current[key]

    backtrack(0, {})
    return result
```

**Output:** 3 × 2 × 2 = 12 configurations. This is useful for:
- Generating test matrices for multi-cloud deployments
- Creating all combinations of feature flags for A/B testing
- Building parameter grids for automated testing

### Infrastructure as Code Generation

**Generating Terraform configurations:**

```python
def generate_terraform_module(template_vars):
    """
    Generate Terraform module with all variable combinations.
    """
    combinations = generate_config_combinations(template_vars)

    for combo in combinations:
        filename = f"module_{combo['region']}_{combo['instance_type']}.tf"
        content = f"""
resource "aws_instance" "server" {{
  ami           = "{combo['ami']}"
  instance_type = "{combo['instance_type']}"
  region        = "{combo['region']}"

  tags = {{
    Name = "server-{combo['region']}-{combo['instance_type']}"
    Environment = "{combo['environment']}"
  }}
}}
"""
        write_file(filename, content)
```

**Kubernetes manifest combinations:**

```python
def generate_k8s_manifests(configs):
    """
    Generate Kubernetes manifests for all config combinations.
    Useful for deploying the same application across multiple environments.
    """
    for config in configs:
        namespace = config['namespace']
        replica_count = config['replicas']
        image = config['image']
        port = config['port']

        manifest = f"""
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {namespace}-app
  namespace: {namespace}
spec:
  replicas: {replica_count}
  selector:
    matchLabels:
      app: {namespace}-app
  template:
    metadata:
      labels:
        app: {namespace}-app
    spec:
      containers:
      - name: app
        image: {image}
        ports:
        - containerPort: {port}
        resources:
          requests:
            memory: "{config['memory']}"
            cpu: "{config['cpu']}"
          limits:
            memory: "{config['memory_limit']}"
            cpu: "{config['cpu_limit']}"
---
apiVersion: v1
kind: Service
metadata:
  name: {namespace}-svc
  namespace: {namespace}
spec:
  type: ClusterIP
  selector:
    app: {namespace}-app
  ports:
  - port: 80
    targetPort: {port}
"""
        write_file(f"k8s_{namespace}.yaml", manifest)
```

### Generating Feature Flag Combinations

```python
def generate_feature_flag_tests(flags):
    """
    Generate test cases for all combinations of feature flags.
    Useful for testing all ON/OFF combinations.
    """
    flag_names = list(flags.keys())
    result = []

    def backtrack(index, current_flags):
        if index == len(flag_names):
            result.append(dict(current_flags))
            return

        flag = flag_names[index]
        for value in [True, False]:  # Each flag is ON or OFF
            current_flags[flag] = value
            backtrack(index + 1, current_flags)
            current_flags[flag] = None  # Undo (None means not set)

    backtrack(0, {})
    return result


# Example usage:
flags = {
    'enable_caching': [True, False],
    'enable_compression': [True, False],
    'enable_logging': [True, False],
    'strict_mode': [True, False]
}

# Generate all 16 combinations and create test configs
combinations = generate_feature_flag_tests(flags)
for combo in combinations:
    test_name = '_'.join(f"{k}_{v}" for k, v in combo.items())
    # Create test configuration file
    pass
```

### Permutations for Service Ordering

**Dependency resolution ordering:** When deploying services, we need to ensure dependencies are deployed before dependents.

```python
def generate_deployment_orders(services, dependencies):
    """
    Generate all valid deployment orders respecting dependencies.
    services: list of service names
    dependencies: dict mapping service -> list of services it depends on
    """
    # First, get all possible permutations
    result = []

    def backtrack(path, remaining):
        if not remaining:
            result.append(list(path))
            return

        for i, service in enumerate(remaining):
            deps = dependencies.get(service, [])
            # Can we add this service? All its deps must be in path already
            if all(dep in path for dep in deps):
                path.append(service)
                new_remaining = remaining[:i] + remaining[i+1:]
                backtrack(path, new_remaining)
                path.pop()

    backtrack([], services)
    return result
```

**This handles cases like:** If service A depends on B and C, B depends on D, then valid orders might include `[D, B, C, A]` but not `[B, A, C, D]` (B's dependency D not satisfied when B is placed).

### Config Matrix for CI/CD Pipelines

```python
def generate_pipeline_matrix(matrix_spec):
    """
    Generate all combinations for CI/CD pipeline matrix.
    matrix_spec = {
        'os': ['ubuntu-latest', 'macos-latest'],
        'python_version': ['3.8', '3.9', '3.10'],
        'db': ['postgres', 'mysql']
    }
    Returns list of dicts for each matrix combination.
    """
    keys = list(matrix_spec.keys())
    result = []

    def backtrack(index, current):
        if index == len(keys):
            result.append(dict(current))

        key = keys[index]
        for value in matrix_spec[key]:
            current[key] = value
            backtrack(index + 1, current)
            del current[key]

    backtrack(0, {})
    return result
```

**GitHub Actions usage:**

```yaml
jobs:
  test:
    strategy:
      matrix:
        include:
          - python_version: "3.8"
            db: "postgres"
          - python_version: "3.10"
            db: "mysql"
    # ... rest of job
```

### Secret Rotation Combinations

```python
def generate_secret_rotation_configs(rotation_policies):
    """
    Generate all combinations of secret rotation configurations.
    rotation_policies = {
        'api_keys': {'interval': [30, 60, 90], 'notify': [True, False]},
        'db_passwords': {'interval': [7, 30], 'auto_rotate': [True, False]}
    }
    """
    result = []

    def backtrack(service, options):
        if not options:
            result.append(dict(service))
            return

        key = list(options.keys())[0]
        values = options[key]

        for value in values:
            service[key] = value
            remaining = {k: v for k, v in options.items() if k != key}
            backtrack(service, remaining)
            del service[key]

    backtrack({}, rotation_policies)
    return result
```

### When Backtracking Matters in DevOps

Backtracking (and especially the permutation/subset patterns) appears in:

1. **Multi-cloud deployment templates** — generating all provider/region/instance combos
2. **Feature flag testing** — all ON/OFF combinations for regression testing
3. **Secret rotation policies** — all interval/notify/auto_rotate combinations
4. **Service deployment ordering** — all valid orders respecting dependencies
5. **Permission matrix generation** — all user/role/permission combinations
6. **Network policy testing** — all CIDR/protocol/port combinations

The backtracking patterns translate directly:
- **Subsets** → selecting which features/components to enable
- **Permutations** → ordering of deployment steps, service startup
- **Combinations with sum** → capacity planning, resource allocation
- **N-Queens** → placing components without conflict (non-overlapping resources)

These become especially relevant as infrastructure grows more complex — the same algorithmic thinking that solves LeetCode hard problems also enables powerful IaC generation and testing automation.