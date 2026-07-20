# The Ultimate Progressive Golang DSA Masterlist

**Execution Strategy:** Do NOT move to Phase 2 until Phase 1 is completely finished. You must build the core muscle memory across *all* patterns before tackling the complex edge cases in Phase 2.

---

## Phase 1: Foundations & Pattern Recognition (Easy & Easy-Medium)
*Goal: Master Go syntax, basic data structures, and core pattern logic across all topics.*

### 1. Arrays & Hashing
- [ ] Contains Duplicate (Easy)
- [ ] Valid Anagram (Easy)
- [ ] Two Sum (Easy)
- [ ] Group Anagrams (Easy-Medium)
- [ ] Top K Frequent Elements (Easy-Medium)
- [ ] Encode and Decode Strings (Easy-Medium) 👑 Premium (Free on Neetcode.io)
> **🟢 Go Checkpoint:** Pre-allocate maps/slices when size is known: `make([]int, 0, n)`. Use `if val, ok := m[key]; ok` for map lookups.

### 2. Two Pointers
- [ ] Valid Palindrome (Easy)
- [ ] Move Zeroes (Easy)
- [ ] Remove Duplicates from Sorted Array (Easy)
- [ ] Two Sum II - Input Array Is Sorted (Easy-Medium)
- [ ] Squares of a Sorted Array (Easy-Medium)
- [ ] Reverse String (Easy-Medium)
> **🟢 Go Checkpoint:** When swapping in Go, use the clean syntax: `arr[i], arr[j] = arr[j], arr[i]`.

### 3. Sliding Window
- [ ] Maximum Average Subarray I (Easy)
- [ ] Contains Duplicate II (Easy)
- [ ] Max Consecutive Ones III (Easy-Medium)
- [ ] Longest Harmonious Subsequence (Easy-Medium)
- [ ] Number of Sub-arrays of Size K and Average >= Threshold (Easy-Medium)
> **🟢 Go Checkpoint:** Strings are immutable in Go. Convert to `[]rune` or `[]byte` if you need to modify them. Use `map[rune]int` for character frequencies.

### 4. Stack & Monotonic Stack
- [ ] Valid Parentheses (Easy)
- [ ] Min Stack (Easy)
- [ ] Baseball Game (Easy)
- [ ] Backspace String Compare (Easy-Medium)
- [ ] Evaluate Reverse Polish Notation (Easy-Medium)
- [ ] Remove All Adjacent Duplicates In String (Easy-Medium)
> **🟢 Go Checkpoint:** Push: `stack = append(stack, val)`. Pop: `val := stack[len(stack)-1]; stack = stack[:len(stack)-1]`.

### 5. Binary Search
- [ ] Binary Search (Easy)
- [ ] First Bad Version (Easy)
- [ ] Guess Number Higher or Lower (Easy)
- [ ] Search Insert Position (Easy-Medium)
- [ ] Arranging Coins (Easy-Medium)
- [ ] Valid Perfect Square (Easy-Medium)
> **🟢 Go Checkpoint:** Prevent integer overflow: `mid := left + (right-left)/2`.

### 6. Linked List
- [ ] Reverse Linked List (Easy)
- [ ] Merge Two Sorted Lists (Easy)
- [ ] Linked List Cycle (Easy)
- [ ] Palindrome Linked List (Easy)
- [ ] Remove Nth Node From End of List (Easy-Medium)
- [ ] Intersection of Two Linked Lists (Easy-Medium)
- [ ] Remove Duplicates from Sorted List (Easy-Medium)
> **🟢 Go Checkpoint:** Always use a `dummy` node (`dummy := &ListNode{Next: head}`) to handle edge cases where the head changes.

### 7. Trees (DFS & BFS)
- [ ] Maximum Depth of Binary Tree (Easy)
- [ ] Invert Binary Tree (Easy)
- [ ] Same Tree (Easy)
- [ ] Subtree of Another Tree (Easy)
- [ ] Lowest Common Ancestor of a BST (Easy-Medium)
- [ ] Path Sum (Easy-Medium)
- [ ] Find Mode in Binary Search Tree (Easy-Medium)
> **🟢 Go Checkpoint:** For BFS queue: `queue := []*TreeNode{root}`. Pop: `node := queue[0]; queue = queue[1:]`.

### 8. Graphs (DFS & BFS)
- [ ] Find if Path Exists in Graph (Easy)
- [ ] Find Center of Star Graph (Easy)
- [ ] Number of Provinces (Easy-Medium)
- [ ] Flood Fill (Easy-Medium)
- [ ] Find Closest Node to Given Two Nodes (Easy-Medium)
> **🟢 Go Checkpoint:** Build adjacency list: `graph := make(map[int][]int)`. Visited tracking: `visited := make(map[int]bool)`.

### 9. Heaps / Priority Queue
- [ ] Kth Largest Element in a Stream (Easy)
- [ ] Last Stone Weight (Easy)
- [ ] Meeting Rooms I (Easy-Medium)
- [ ] K Closest Points to Origin (Easy-Medium)
- [ ] Top K Frequent Elements (Easy-Medium)
> **🟢 Go Checkpoint:** Memorize the `container/heap` interface implementation.

### 10. Backtracking
- [ ] Subsets (Easy-Medium)
- [ ] Combination Sum (Easy-Medium)
- [ ] Letter Combinations of a Phone Number (Easy-Medium)
> **🟢 Go Checkpoint:** When you "undo" a choice, you must truncate the slice: `path = path[:len(path)-1]`.

### 11. Dynamic Programming (1D & 2D)
- [ ] Climbing Stairs (Easy)
- [ ] Pascal's Triangle (Easy)
- [ ] Fibonacci Number (Easy)
- [ ] House Robber (Easy-Medium)
- [ ] Best Time to Buy and Sell Stock (Easy-Medium)
- [ ] Min Cost Climbing Stairs (Easy-Medium)
> **🟢 Go Checkpoint:** 2D slice initialization requires a loop in Go.

### 12. Intervals & Greedy
- [ ] Meeting Rooms I (Easy)
- [ ] Merge Intervals (Easy-Medium)
- [ ] Insert Interval (Easy-Medium)
- [ ] Non-overlapping Intervals (Easy-Medium)
> **🟢 Go Checkpoint:** Use `sort.Slice` with custom comparators for intervals.

---

## Phase 2: Core Interview (Medium)
*Goal: Apply patterns to complex scenarios. This is where 80% of real interviews live.*

### 1. Arrays & Hashing
- [ ] Product of Array Except Self
- [ ] Longest Consecutive Sequence
- [ ] Subarray Sum Equals K
- [ ] Find All Duplicates in an Array

### 2. Two Pointers
- [ ] 3Sum
- [ ] Container With Most Water
- [ ] Sort Colors
- [ ] Rotate Array

### 3. Sliding Window
- [ ] Longest Substring Without Repeating Characters
- [ ] Permutation in String
- [ ] Frequency of the Most Frequent Character
- [ ] Maximum Number of Vowels in a Substring of Given Length

### 4. Stack & Monotonic Stack
- [ ] Daily Temperatures
- [ ] Next Greater Element I
- [ ] Asteroid Collision
- [ ] Validate Stack Sequences

### 5. Binary Search
- [ ] Search in Rotated Sorted Array
- [ ] Find Minimum in Rotated Sorted Array
- [ ] Time Based Key-Value Store
- [ ] Single Element in a Sorted Array

### 6. Linked List
- [ ] Add Two Numbers
- [ ] Reorder List
- [ ] Remove Duplicates from Sorted List II
- [ ] Rotate List

### 7. Trees (DFS & BFS)
- [ ] Binary Tree Level Order Traversal (BFS)
- [ ] Validate Binary Search Tree
- [ ] Kth Smallest Element in a BST
- [ ] Binary Tree Right Side View
- [ ] Good Node in Binary Tree

### 8. Graphs (DFS & BFS)
- [ ] Number of Islands
- [ ] Clone Graph
- [ ] Rotting Oranges
- [ ] Pacific Atlantic Water Flow
- [ ] Surrounded Regions

### 9. Heaps / Priority Queue
- [ ] Find Median from Data Stream
- [ ] Task Scheduler
- [ ] Design Twitter
- [ ] Min Cost to Connect All Points (Prim's)

### 10. Backtracking
- [ ] Combination Sum II
- [ ] Permutations
- [ ] Subsets II
- [ ] Word Search
- [ ] Generate Parentheses

### 11. Dynamic Programming (1D & 2D)
- [ ] Coin Change
- [ ] Longest Increasing Subsequence
- [ ] Unique Paths
- [ ] Longest Common Subsequence
- [ ] Word Break

### 12. Intervals & Greedy
- [ ] Meeting Rooms II
- [ ] Minimum Number of Arrows to Burst Balloons
- [ ] Task Scheduler
- [ ] Gas Station

---

## Phase 3: The Differentiators (Medium-Hard)
*Goal: SDE-2 level difficulty. Complex edge cases and constraints, but still relying on a single core pattern.*

### 1. Arrays & Hashing
*(See Phase 4 for Hard array patterns)*

### 2. Two Pointers
- [ ] Minimum Size Subarray Sum

### 3. Sliding Window
*(See Phase 4 for Hard sliding window patterns)*

### 4. Stack & Monotonic Stack
*(See Phase 4 for Hard stack patterns)*

### 5. Binary Search
- [ ] Koko Eating Bananas (Binary search on *answer space*)

### 6. Linked List
- [ ] Copy List with Random Pointer
- [ ] Find the Duplicate Number

### 7. Trees (DFS & BFS)
- [ ] Lowest Common Ancestor of a Binary Tree
- [ ] Count Complete Tree Nodes

### 8. Graphs (DFS & BFS)
- [ ] Course Schedule (Topological Sort)
- [ ] Course Schedule II

### 9. Heaps / Priority Queue
- [ ] Minimum Cost to Connect Sticks

### 10. Backtracking
- [ ] Palindrome Partitioning

### 11. Dynamic Programming (1D & 2D)
*(See Phase 4 for Hard DP patterns)*

### 12. Intervals & Greedy
- [ ] Find Right Interval
- [ ] Car Fleet

---

## Phase 4: The Final Boss (Hard)
*Goal: Senior Engineering level. Requires combining multiple patterns, optimal space complexity, and advanced data structures.*

### 1. Arrays & Hashing
- [ ] First Missing Positive
- [ ] Minimum Window Substring

### 2. Two Pointers
- [ ] Trapping Rain Water

### 3. Sliding Window
- [ ] Minimum Window Substring
- [ ] Sliding Window Maximum

### 4. Stack & Monotonic Stack
- [ ] Largest Rectangle in Histogram
- [ ] Trapping Rain Water (Stack approach)

### 5. Binary Search
- [ ] Find in Mountain Array
- [ ] Median of Two Sorted Arrays

### 6. Linked List
- [ ] Reverse Nodes in k-Group

### 7. Trees (DFS & BFS)
- [ ] Serialize and Deserialize Binary Tree
- [ ] Binary Tree Maximum Path Sum

### 8. Graphs (DFS & BFS)
- [ ] Word Ladder
- [ ] Alien Dictionary

### 9. Heaps / Priority Queue
- [ ] Merge k Sorted Lists
- [ ] IPO

### 10. Backtracking
- [ ] N-Queens
- [ ] Sudoku Solver

### 11. Dynamic Programming (1D & 2D)
- [ ] Maximum Profit in Job Scheduling
- [ ] Burst Balloons
- [ ] Regular Expression Matching
- [ ] Distinct Subsequences

### 12. Intervals & Greedy
- [ ] Employee Free Time
