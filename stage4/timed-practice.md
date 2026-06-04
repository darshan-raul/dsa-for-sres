# Stage 4 — Timed Practice Methodology

**Module:** stage4/timed-practice.md  
**Goal:** Build speed and pattern recognition under real interview conditions.

---

## Why Timing Changes Everything

You can solve a Medium problem in 90 minutes alone. But in a 25-minute interview, with someone watching, your brain works differently. Timing:
- Exposes weaknesses in your mental framework (you can hide them without a timer)
- Builds the "talk while thinking" muscle
- Creates the adrenaline habit so real interviews feel normal
- Forces you to make decisions faster (approach, when to pivot, when to ask for hints)

If you only practice without a timer, you'll freeze in real interviews.

---

## The 25-Minute Rule

For each problem:
- **25 minutes** — working time (including thinking, coding, testing)
- If you're not done in 25 min, mark it incomplete
- Review the solution (20 min), then re-implement from memory

**Difficulty targets:**
- **Easy:** 10–15 min (you should be able to do this fast)
- **Medium:** 20–25 min
- **Hard:** 30–40 min (partial credit for approach is fine)

**The 25-min wall forces:**
- Faster pattern recognition (you see it faster because you have to)
- Quick decision-making (two-pointer vs hashmap vs sliding window)
- Time-boxing your approach (if 5 min in and no code, you're doing something wrong)

---

## The Timer Setup

```bash
# Option 1: Use your phone or a simple timer
# Option 2: Use LeetCode's built-in timer (problem page → timer icon)
# Option 3: Use a simple terminal command

# Terminal timer (macOS/Linux):
# Run in background, forget about it until it rings
sleep 1500 && osascript -e 'display notification "25 min done!" with title "DSA Practice"'

# Or use a dedicated timer app with sound alert
```

**Conditions for a real practice session:**
- One monitor only (no second screen with the answer)
- No notes open except the problem statement
- Paper or whiteboard for rough work (interview conditions)
- Timer running the whole time

---

## 6-Week Sprint Schedule

```
Week 1 — Easy problems only (build confidence + pattern recognition)
  Mon: NeetCode #1 Two Sum (hashmap)
  Tue: NeetCode #2 Contains Duplicate (hashset)
  Wed: NeetCode #5 Valid Anagram (hashmap)
  Thu: NeetCode #6 Valid Parentheses (stack)
  Fri: NeetCode #7 Reverse Linked List (linked list)
  Weekend: Review, read problem-solving-framework.md if you haven't

Week 2 — Easy continued (more patterns)
  Mon: NeetCode #11 Binary Search
  Tue: NeetCode #13 Valid Palindrome (two-pointer)
  Wed: NeetCode #14 Two Sum II (sorted) (two-pointer)
  Thu: NeetCode #18 Maximum Depth of Binary Tree (tree/DFS)
  Fri: NeetCode #22 Climbing Stairs (1D DP)
  Weekend: First mock interview (Pramp)

Week 3 — Easy + Medium (introduce harder patterns)
  Mon: NeetCode #24 Longest Substring Without Repeating (sliding window)
  Tue: NeetCode #33 Search in Rotated Array (binary search)
  Wed: NeetCode #41 Number of Islands (BFS/DFS)
  Thu: NeetCode #42 Container With Most Water (two-pointer)
  Fri: NeetCode #43 Product of Array Except Self (array)
  Weekend: Review weak patterns (go back to Stage 3 modules)

Week 4 — Medium focus (DP is where most people struggle)
  Mon: NeetCode #47 House Robber (1D DP)
  Tue: NeetCode #49 Longest Increasing Subsequence (DP)
  Wed: NeetCode #52 Merge Intervals (array)
  Thu: NeetCode #53 Course Schedule (topological sort)
  Fri: NeetCode #55 Jump Game (greedy)
  Weekend: Second mock interview

Week 5 — Medium + Hard
  Mon: NeetCode #57 3Sum (two-pointer)
  Tue: NeetCode #61 Subsets (backtracking)
  Wed: NeetCode #63 Word Search (DFS)
  Thu: NeetCode #67 Trapping Rain Water (two-pointer)
  Fri: NeetCode #71 Word Ladder (BFS)
  Weekend: Third mock interview

Week 6 — Review weak areas + hard problems
  Mon: NeetCode #73 Serialize/Deserialize Binary Tree
  Tue: NeetCode #74 Binary Tree Maximum Path Sum
  Wed: NeetCode #75 Median of Two Sorted Arrays
  Thu: Do 5 problems from scratch (no hints, 25-min timer each)
  Fri: Light review, don't cram the night before
```

---

## Weakness Tracking Log

Keep a simple log after each problem:

```
Date | Problem | Pattern | Difficulty | Result | Notes
------+----------+---------+-----------+--------+------
06-04 | Two Sum | Hashmap | Easy | Solved in 12min ✓ |
06-05 | Container With Most Water | Two Pointer | Medium | Solved in 28min (hint at 20) |
06-06 | Jump Game | Greedy | Medium | Failed — didn't see greedy approach |
```

**After week 1:** Look at your log. Which patterns have the most failures?
→ Those patterns get extra reps in Week 3.

**After week 4:** Look at your log. Is DP consistently failing?
→ Go back to stage3/dynamic-programming.md and do the exercises.

---

## The Review Protocol (Most Important)

For each problem (solved or not), spend 20 minutes after:

**1. If you solved it:**
- Close the tab. Re-implement from memory. If you can't, it wasn't solid.
- Check: Could you solve it without hints? Yes → mark solid. No → needs review.
- Ask: Was there a cleaner implementation? What would you do differently?

**2. If you needed a hint:**
- Write down: The hint you got. What pattern does it map to? Which Stage 3 module would have taught you this?
- Do 2 more problems of that pattern before moving on.

**3. If you failed completely:**
- Read the solution thoroughly. Understand WHY your approach failed.
- Write a one-line summary: "Failed because I didn't recognize this was a sliding window problem."
- Go to the relevant Stage 3 module and do the exercises.
- Do 3 more problems of that pattern.

---

## Pattern → Problem Mapping (Quick Reference)

When you need to practice a specific pattern, use this:

```
Binary Search:
  → NeetCode #11 (Binary Search)
  → NeetCode #33 (Search in Rotated Array)
  → NeetCode #54 (Find Minimum in Rotated Array)
  → NeetCode #56 (Find First and Last Position)

Two Pointer:
  → NeetCode #13 (Valid Palindrome)
  → NeetCode #14 (Two Sum II)
  → NeetCode #15 (Container With Most Water)
  → NeetCode #16 (Trapping Rain Water)
  → NeetCode #17 (3Sum)

Sliding Window:
  → NeetCode #4 (Longest Substring Without Repeating)
  → NeetCode #5 (Longest Repeating Character Replacement)
  → NeetCode #10 (Find All Anagrams)

Hash Map:
  → NeetCode #1 (Two Sum)
  → NeetCode #2 (Contains Duplicate)
  → NeetCode #7 (Valid Anagram)

Stack:
  → NeetCode #6 (Valid Parentheses)
  → NeetCode #24 (Backspace String Compare)

Linked List:
  → NeetCode #18 (Reverse Linked List)
  → NeetCode #19 (Merge Two Sorted Lists)
  → NeetCode #20 (Linked List Cycle)
  → NeetCode #21 (Remove Nth Node From End)

Tree/DFS:
  → NeetCode #28 (Maximum Depth of Binary Tree)
  → NeetCode #31 (Validate Binary Search Tree)
  → NeetCode #33 (Construct Binary Tree from Preorder and Inorder)

Graph/BFS:
  → NeetCode #25 (Number of Islands)
  → NeetCode #36 (Rotting Oranges)
  → NeetCode #37 (Course Schedule)
  → NeetCode #40 (Word Ladder)

Dynamic Programming:
  → NeetCode #42 (Climbing Stairs)
  → NeetCode #47 (House Robber)
  → NeetCode #48 (House Robber II)
  → NeetCode #49 (Longest Increasing Subsequence)
  → NeetCode #50 (Longest Common Subsequence)

Backtracking:
  → NeetCode #57 (Generate Parentheses)
  → NeetCode #59 (Subsets)
  → NeetCode #61 (Permutations)

Greedy:
  → NeetCode #51 (Jump Game)
  → NeetCode #66 (Gas Station)
  → NeetCode #69 (Task Scheduler)
```

---

## Difficulty Self-Assessment

After each problem, mark yourself:

```
Solid (can do in 10 min without hints):
  🔵 Two Sum, Contains Duplicate, Valid Anagram, Valid Parentheses,
     Reverse Linked List, Binary Search, Valid Palindrome, Climbing Stairs

Needs Review (took 15-25 min or needed hints):
  🟡 Longest Substring, Search in Rotated Array, Number of Islands,
     Container With Most Water, House Robber, Merge Intervals,
     Valid Palindrome II

Redo (failed or took > 30 min):
  🔴 3Sum, Trapping Rain Water, Jump Game, Word Ladder,
     Serialize/Deserialize Binary Tree, Median of Two Sorted Arrays
```

Focus extra reps on 🟡 and 🔴 problems until they become 🔵.

---

## Environment Setup

**The night before each session:**
- Close all other tabs except LeetCode
- Open the problem in a fresh browser tab (no saved solutions)
- Set a physical timer (phone works)
- Have paper for rough work

**If you use VS Code for practice:**
- Don't use IntelliSense/autocomplete — interview conditions won't have it
- Time yourself manually
- Write tests on paper, not in the code

**Recording your session:**
- Use Loom (loom.com) to record your screen while solving
- Watch it back later and see where you got stuck
- Or just note in your log: "Took too long on step 2 — should have picked two-pointer faster"