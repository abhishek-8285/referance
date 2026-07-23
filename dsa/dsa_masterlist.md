# The Ultimate Progressive Golang DSA Masterlist

> **Execution Strategy**: Do NOT move to Phase 2 until Phase 1 is completely finished. Master core Go syntax and pattern recognition across all topics first.

---

## 📊 Masterlist Progress Tracker

- **Phase 1: Foundations (Easy & Easy-Medium)**: `0 / 68` Completed
- **Phase 2: Core Interview (Medium)**: `0 / 52` Completed
- **Phase 3: The Differentiators (Medium-Hard)**: `0 / 18` Completed
- **Phase 4: The Final Boss (Hard)**: `0 / 16` Completed

---

## Phase 1: Foundations & Pattern Recognition (Easy & Easy-Medium)
*Goal: Master Go syntax, basic data structures, and core pattern logic across all topics.*

### 1. Arrays & Hashing
- [ ] Contains Duplicate (Easy — LeetCode 217)
- [ ] Valid Anagram (Easy — LeetCode 242)
- [ ] Two Sum (Easy — LeetCode 1)
- [ ] Group Anagrams (Medium — LeetCode 49)
- [ ] Top K Frequent Elements (Medium — LeetCode 347)
- [ ] Encode and Decode Strings (Medium — LeetCode 271 🔒 Premium / Free on Neetcode)
> **🟢 Go Checkpoint:** Pre-allocate maps/slices when size is known: `make([]int, 0, n)`. Use `if val, ok := m[key]; ok` for map lookups.

### 2. Two Pointers
- [ ] Valid Palindrome (Easy — LeetCode 125)
- [ ] Move Zeroes (Easy — LeetCode 283)
- [ ] Remove Duplicates from Sorted Array (Easy — LeetCode 26)
- [ ] Two Sum II - Input Array Is Sorted (Medium — LeetCode 167)
- [ ] Squares of a Sorted Array (Easy — LeetCode 977)
- [ ] Reverse String (Easy — LeetCode 344)
- [ ] 4Sum (Medium — LeetCode 18) — *Sorting + Two Pointers*
> **🟢 Go Checkpoint:** Swapping elements in Go: `arr[i], arr[j] = arr[j], arr[i]`.

### 3. Sliding Window
- [ ] Maximum Average Subarray I (Easy — LeetCode 643)
- [ ] Contains Duplicate II (Easy — LeetCode 219)
- [ ] Max Consecutive Ones III (Medium — LeetCode 1004)
- [ ] Longest Harmonious Subsequence (Easy — LeetCode 594)
- [ ] Number of Sub-arrays of Size K and Average >= Threshold (Medium — LeetCode 1343)
- [ ] Max Length Subarray with K Distinct Elements (Medium — LeetCode 904)
> **🟢 Go Checkpoint:** Strings are immutable in Go. Convert to `[]rune` or `[]byte` if you need to modify them. Use `map[rune]int` for character frequencies.

### 4. Stack, Monotonic Stack & HashMap Combinations
- [ ] Valid Parentheses (Easy — LeetCode 20)
- [ ] Min Stack (Medium — LeetCode 155)
- [ ] Baseball Game (Easy — LeetCode 682)
- [ ] Backspace String Compare (Easy — LeetCode 844)
- [ ] Evaluate Reverse Polish Notation (Medium — LeetCode 150)
- [ ] Remove All Adjacent Duplicates In String (Easy — LeetCode 1047)
- [ ] Next Greater Element I (Easy — LeetCode 496) — *Monotonic Stack + HashMap*
> **🟢 Go Checkpoint:** Push: `stack = append(stack, val)`. Pop: `val := stack[len(stack)-1]; stack = stack[:len(stack)-1]`.

### 5. Binary Search (Including Binary Search on Answer Space)
- [ ] Binary Search (Easy — LeetCode 704)
- [ ] First Bad Version (Easy — LeetCode 278)
- [ ] Guess Number Higher or Lower (Easy — LeetCode 374)
- [ ] Search Insert Position (Easy — LeetCode 35)
- [ ] Arranging Coins (Easy — LeetCode 441)
- [ ] Valid Perfect Square (Easy — LeetCode 367)
- [ ] Koko Eating Bananas (Medium — LeetCode 875) — *Binary Search on Answer Space*
- [ ] Capacity To Ship Packages Within D Days (Medium — LeetCode 1011) — *Binary Search on Answer Space*
> **🟢 Go Checkpoint:** Prevent integer overflow: `mid := left + (right-left)/2`.

### 6. Linked List
- [ ] Reverse Linked List (Easy — LeetCode 206)
- [ ] Merge Two Sorted Lists (Easy — LeetCode 21)
- [ ] Linked List Cycle (Easy — LeetCode 141)
- [ ] Palindrome Linked List (Easy — LeetCode 234)
- [ ] Remove Nth Node From End of List (Medium — LeetCode 19)
- [ ] Intersection of Two Linked Lists (Easy — LeetCode 160)
- [ ] Remove Duplicates from Sorted List (Easy — LeetCode 83)
> **🟢 Go Checkpoint:** Always use a `dummy` node (`dummy := &ListNode{Next: head}`) to handle edge cases where the head changes.

### 7. Trees (DFS, BFS & Tree DP)
- [ ] Maximum Depth of Binary Tree (Easy — LeetCode 104)
- [ ] Invert Binary Tree (Easy — LeetCode 226)
- [ ] Same Tree (Easy — LeetCode 100)
- [ ] Subtree of Another Tree (Easy — LeetCode 572)
- [ ] Lowest Common Ancestor of a BST (Medium — LeetCode 235)
- [ ] Path Sum (Easy — LeetCode 112)
- [ ] Find Mode in Binary Search Tree (Easy — LeetCode 501)
- [ ] House Robber III (Medium — LeetCode 337) — *Tree DP*
> **🟢 Go Checkpoint:** BFS queue: `queue := []*TreeNode{root}`. Pop: `node := queue[0]; queue = queue[1:]`.

### 8. Graphs (DFS & BFS)
- [ ] Find if Path Exists in Graph (Easy — LeetCode 1971)
- [ ] Find Center of Star Graph (Easy — LeetCode 1791)
- [ ] Number of Provinces (Medium — LeetCode 547)
- [ ] Flood Fill (Easy — LeetCode 733)
- [ ] Find Closest Node to Given Two Nodes (Medium — LeetCode 2359)
> **🟢 Go Checkpoint:** Build adjacency list: `graph := make(map[int][]int)`. Visited tracking: `visited := make(map[int]bool)`.

### 9. Heaps / Priority Queue + Greedy
- [ ] Kth Largest Element in a Stream (Easy — LeetCode 703)
- [ ] Last Stone Weight (Easy — LeetCode 1046)
- [ ] Meeting Rooms I (Easy — LeetCode 252 🔒 Premium)
- [ ] K Closest Points to Origin (Medium — LeetCode 973)
- [ ] Task Scheduler (Medium — LeetCode 621) — *Greedy + Priority Queue*
> **🟢 Go Checkpoint:** Memorize the `container/heap` interface (`Len`, `Less`, `Swap`, `Push`, `Pop`).

### 10. Backtracking & Permutations
- [ ] Subsets (Medium — LeetCode 78)
- [ ] Combination Sum (Medium — LeetCode 39)
- [ ] Letter Combinations of a Phone Number (Medium — LeetCode 17)
- [ ] Permutations (Medium — LeetCode 46) — *String/Slice Backtracking*
> **🟢 Go Checkpoint:** When undoing a choice in backtracking, truncate the slice: `path = path[:len(path)-1]`.

### 11. Dynamic Programming (1D & 2D)
- [ ] Climbing Stairs (Easy — LeetCode 70)
- [ ] Pascal's Triangle (Easy — LeetCode 118)
- [ ] Fibonacci Number (Easy — LeetCode 509)
- [ ] House Robber (Medium — LeetCode 198) — *1D DP*
- [ ] House Robber II (Medium — LeetCode 213) — *Circular 1D DP*
- [ ] Best Time to Buy and Sell Stock (Easy — LeetCode 121)
- [ ] Min Cost Climbing Stairs (Easy — LeetCode 746)
> **🟢 Go Checkpoint:** 2D slice initialization requires a loop in Go: `dp := make([][]int, m); for i := range dp { dp[i] = make([]int, n) }`.

### 12. Intervals & Greedy
- [ ] Merge Intervals (Medium — LeetCode 56)
- [ ] Insert Interval (Medium — LeetCode 57)
- [ ] Non-overlapping Intervals (Medium — LeetCode 435)
> **🟢 Go Checkpoint:** Use `sort.Slice` with custom comparators for interval sorting.

---

## Phase 2: Core Interview (Medium)
*Goal: Apply patterns to complex scenarios. This is where 80% of real interviews live.*

### 1. Arrays & Hashing
- [ ] Product of Array Except Self (LeetCode 238)
- [ ] Longest Consecutive Sequence (LeetCode 128)
- [ ] Subarray Sum Equals K (LeetCode 560)
- [ ] Find All Duplicates in an Array (LeetCode 442)

### 2. Two Pointers
- [ ] 3Sum (LeetCode 15)
- [ ] Container With Most Water (LeetCode 11)
- [ ] Sort Colors (LeetCode 75)
- [ ] Rotate Array (LeetCode 189)

### 3. Sliding Window
- [ ] Longest Substring Without Repeating Characters (LeetCode 3)
- [ ] Permutation in String (LeetCode 567)
- [ ] Frequency of the Most Frequent Character (LeetCode 1838)
- [ ] Maximum Number of Vowels in a Substring of Given Length (LeetCode 1456)

### 4. Stack & Monotonic Stack
- [ ] Daily Temperatures (LeetCode 739)
- [ ] Asteroid Collision (LeetCode 735)
- [ ] Validate Stack Sequences (LeetCode 946)

### 5. Binary Search
- [ ] Search in Rotated Sorted Array (LeetCode 33)
- [ ] Find Minimum in Rotated Sorted Array (LeetCode 153)
- [ ] Time Based Key-Value Store (LeetCode 981)
- [ ] Single Element in a Sorted Array (LeetCode 540)

### 6. Linked List
- [ ] Add Two Numbers (LeetCode 2)
- [ ] Reorder List (LeetCode 143)
- [ ] Remove Duplicates from Sorted List II (LeetCode 82)
- [ ] Rotate List (LeetCode 61)

### 7. Trees (DFS & BFS)
- [ ] Binary Tree Level Order Traversal (LeetCode 102)
- [ ] Validate Binary Search Tree (LeetCode 98)
- [ ] Kth Smallest Element in a BST (LeetCode 230)
- [ ] Binary Tree Right Side View (LeetCode 199)
- [ ] Count Good Nodes in Binary Tree (LeetCode 1448)

### 8. Graphs (DFS & BFS)
- [ ] Number of Islands (LeetCode 200)
- [ ] Clone Graph (LeetCode 133)
- [ ] Rotting Oranges (LeetCode 994)
- [ ] Pacific Atlantic Water Flow (LeetCode 417)
- [ ] Surrounded Regions (LeetCode 130)

### 9. Heaps / Priority Queue
- [ ] Find Median from Data Stream (LeetCode 295)
- [ ] Design Twitter (LeetCode 355)
- [ ] Min Cost to Connect All Points (LeetCode 1584 — Prim's Algorithm)

### 10. Backtracking
- [ ] Combination Sum II (LeetCode 40)
- [ ] Subsets II (LeetCode 90)
- [ ] Word Search (LeetCode 79)
- [ ] Generate Parentheses (LeetCode 22)

### 11. Dynamic Programming (1D & 2D)
- [ ] Coin Change (LeetCode 322)
- [ ] Longest Increasing Subsequence (LeetCode 300)
- [ ] Unique Paths (LeetCode 62)
- [ ] Longest Common Subsequence (LeetCode 1143)
- [ ] Word Break (LeetCode 139)

### 12. Intervals & Greedy
- [ ] Meeting Rooms II (LeetCode 253 🔒 Premium)
- [ ] Minimum Number of Arrows to Burst Balloons (LeetCode 452)
- [ ] Gas Station (LeetCode 134)

---

## Phase 3: The Differentiators (Medium-Hard)
*Goal: SDE-2 level difficulty. Complex edge cases and constraints relying on single or dual core patterns.*

### 1. Two Pointers & Sliding Window
- [ ] Minimum Size Subarray Sum (LeetCode 209)
- [ ] Minimum Window Substring (LeetCode 76)

### 2. Linked List & Fast/Slow Pointers
- [ ] Copy List with Random Pointer (LeetCode 138)
- [ ] Find the Duplicate Number (LeetCode 287 — Floyd's Tortoise & Hare)

### 3. Trees & Graphs
- [ ] Lowest Common Ancestor of a Binary Tree (LeetCode 236)
- [ ] Count Complete Tree Nodes (LeetCode 222)
- [ ] Course Schedule (LeetCode 207 — Topological Sort / Kahn's)
- [ ] Course Schedule II (LeetCode 210)

### 4. Heaps & Backtracking
- [ ] Minimum Cost to Connect Sticks (LeetCode 1167 🔒 Premium)
- [ ] Palindrome Partitioning (LeetCode 131)

### 5. Intervals & Greedy
- [ ] Find Right Interval (LeetCode 436)
- [ ] Car Fleet (LeetCode 853)

---

## Phase 4: The Final Boss (Hard)
*Goal: Senior Engineering level mastery. Combining multiple data structures, optimal space complexity, and advanced algorithms.*

### 1. Arrays, Strings & Monotonic Queue
- [ ] First Missing Positive (LeetCode 41)
- [ ] Sliding Window Maximum (LeetCode 239)
- [ ] Largest Rectangle in Histogram (LeetCode 84)

### 2. Advanced Two Pointers & Binary Search
- [ ] Trapping Rain Water (LeetCode 42)
- [ ] Find in Mountain Array (LeetCode 1095)
- [ ] Median of Two Sorted Arrays (LeetCode 4)

### 3. Advanced Trees & Graphs
- [ ] Reverse Nodes in k-Group (LeetCode 25)
- [ ] Serialize and Deserialize Binary Tree (LeetCode 297)
- [ ] Binary Tree Maximum Path Sum (LeetCode 124)
- [ ] Word Ladder (LeetCode 127)
- [ ] Alien Dictionary (LeetCode 269 🔒 Premium)

### 4. Advanced Heaps & Backtracking
- [ ] Merge k Sorted Lists (LeetCode 23)
- [ ] IPO (LeetCode 502)
- [ ] N-Queens (LeetCode 51)
- [ ] Sudoku Solver (LeetCode 37)

### 5. Advanced Dynamic Programming
- [ ] Maximum Profit in Job Scheduling (LeetCode 1235)
- [ ] Burst Balloons (LeetCode 312)
- [ ] Regular Expression Matching (LeetCode 10)
- [ ] Distinct Subsequences (LeetCode 115)
- [ ] Employee Free Time (LeetCode 759 🔒 Premium)
