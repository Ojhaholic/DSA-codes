# DSA Pattern Master Roadmap

> A placement-focused problem map built for **pattern recognition**, not random problem grinding.

| | |
|---|---|
| **Daily budget** | 1–1.5 hours |
| **Strategy** | Canonical problems → pattern recognition → spaced revision |
| **Scope** | 18 high-value patterns · ~100 core problems · ~190 hours |
| **First-pass coverage** | ~5–8 months at 1–1.5 h/day, with revision continuing afterwards |

> **Core principle:** A problem is "learned" only when you can **identify its pattern**, **explain why it works**, **reproduce the solution without copying**, and **solve a nearby variation**.

---

## Table of Contents

1. [How to Use This Roadmap](#1-how-to-use-this-roadmap)
2. [Learning Order at a Glance](#2-learning-order-at-a-glance)
3. [Phase 0 — Java + Big-O Foundations](#phase-0--java--big-o-foundations)
4. [Phase 1 — Arrays + Hashing](#phase-1--arrays--hashing)
5. [Phase 2 — Window + Search](#phase-2--window--search)
6. [Phase 3 — Pointers + Trees](#phase-3--pointers--trees)
7. [Phase 4 — Graphs + Heaps](#phase-4--graphs--heaps)
8. [Phase 5 — Intervals, Greedy + Backtracking](#phase-5--intervals-greedy--backtracking)
9. [Phase 6 — Dynamic Programming](#phase-6--dynamic-programming)
10. [Phase 7 — Polish](#phase-7--polish)
11. [Pattern Recognition Cheat Sheet](#pattern-recognition-cheat-sheet)
12. [Readiness Metrics](#readiness-metrics)
13. [Placement Readiness Checklist](#placement-readiness-checklist)

**Legend:** 🟢 Easy · 🟡 Medium · 🔴 Hard · ★ = interview value (out of 5) · 🔁 = repeat from an earlier pattern (re-solve, don't skip)

---

## 1. How to Use This Roadmap

Don't treat this as a checklist where every problem gets one attempt and a tick. The goal is **pattern transfer**: after learning a pattern, you should recognise it in a problem you've never seen.

### Per-problem workflow

| Step | What to do | Time |
|---|---|---|
| 1 | Attempt the problem without the solution/editorial | 20–45 min |
| 2 | State the brute force and its bottleneck | 5 min |
| 3 | Name the pattern **before** coding the optimal solution | 1–2 min |
| 4 | Study the optimal idea only if genuinely stuck | 10–20 min |
| 5 | Close the solution and code it from memory | 10–20 min |
| 6 | Record pattern, invariant, complexity and mistake | 5 min |
| 7 | Re-solve after **1 day, 7 days, ~30 days** | 5–20 min |

### The 90-minute daily template

| Time | Block | Activity |
|---|---|---|
| 10 min | Revision | Redo yesterday's problem mentally or from a blank editor |
| 45–55 min | New problem | Attempt, derive, code, test |
| 15–20 min | Post-solve | Understand the editorial/optimal approach; rewrite without copying |
| 5–10 min | Log | Pattern + key observation + time/space + mistake |

> **Golden rule:** If you can't solve a problem after a reasonable attempt, don't spend two hours staring at it. Learn the missing idea, close the solution, and reproduce it yourself. The objective is the pattern, not suffering.

---

## 2. Learning Order at a Glance

Patterns are ordered so each one builds on the prerequisites of the ones before it. Inside each pattern, problems go **Easy → Medium → Hard**.

| Phase | Focus | Patterns (in order) | Approx. time |
|---|---|---|---|
| 0 | Java + Big-O foundations | Language + collections + recursion basics | 1–2 weeks |
| 1 | Arrays + Hashing | Arrays/Hashing → Two Pointers → Prefix Sum | 3–4 weeks |
| 2 | Window + Search | Sliding Window → Binary Search → Stack/Monotonic Stack | 3–4 weeks |
| 3 | Pointers + Trees | Linked List → Tree DFS → Tree BFS | 3–4 weeks |
| 4 | Graphs + Heaps | Graph DFS/BFS (incl. Topological Sort) → Heap | 3–4 weeks |
| 5 | Greedy + Backtracking | Intervals → Greedy → Backtracking | 2–3 weeks |
| 6 | DP | 1D DP → 2D DP / Subsequences | 4–6 weeks |
| 7 | Polish | Bit Manipulation → Trie → mixed unseen problems → mocks | 2–4 weeks |

### Pattern summary

| # | Pattern | Phase | Value | Est. time | Problems |
|---|---|---|---|---|---|
| 1 | Arrays + Hashing | 1 | ★★★★★ | 8–12 h | 8 |
| 2 | Two Pointers | 1 | ★★★★★ | 8–12 h | 6 |
| 3 | Prefix Sum | 1 | ★★★★☆ | 5–8 h | 4 |
| 4 | Sliding Window | 2 | ★★★★★ | 10–14 h | 7 |
| 5 | Binary Search | 2 | ★★★★★ | 10–14 h | 7 |
| 6 | Stack + Monotonic Stack | 2 | ★★★★★ | 8–12 h | 6 |
| 7 | Linked List | 3 | ★★★★☆ | 8–12 h | 6 |
| 8 | Trees — DFS / Recursion | 3 | ★★★★★ | 12–16 h | 7 |
| 9 | Tree BFS / Level Order | 3 | ★★★★☆ | 5–8 h | 4 |
| 10 | Graph DFS / BFS | 4 | ★★★★★ | 14–18 h | 7 |
| 11 | Heap / Priority Queue | 4 | ★★★★☆ | 8–12 h | 5 |
| 12 | Intervals | 5 | ★★★★☆ | 5–8 h | 4 |
| 13 | Greedy | 5 | ★★★★☆ | 8–12 h | 5 |
| 14 | Backtracking | 5 | ★★★★☆ | 10–14 h | 6 |
| 15 | DP — 1D | 6 | ★★★★★ | 12–18 h | 6 |
| 16 | DP — 2D / Subsequences | 6 | ★★★★★ | 14–20 h | 5 |
| 17 | Bit Manipulation | 7 | ★★★☆☆ | 4–6 h | 5 |
| 18 | Trie | 7 | ★★☆☆☆ | 5–8 h | 3 |

> Don't wait for a pattern to feel "complete" before moving on. Learn the canonical set, test yourself on an unfamiliar variation, then move forward. Mixed practice later is where recognition becomes durable.

---

## Phase 0 — Java + Big-O Foundations

**Time:** 1–2 weeks

Get comfortable with the tools every later pattern assumes:

- Arrays, Strings, `StringBuilder`, loops, methods
- Classes, objects, references
- `HashMap`, `HashSet`
- `Stack` / `Deque`, `Queue`, `PriorityQueue`, `Comparator`
- Recursion basics
- Big-O for time and space

---

## Phase 1 — Arrays + Hashing

### 1. Arrays + Hashing

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★★ | 8–12 h | Java arrays, loops, String basics, HashMap/HashSet |

**Recognition trigger:** Need fast lookup, frequency/counting, duplicates, pair matching, grouping, or remembering what has appeared.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Two Sum | 🟢 Easy | [two-sum](https://leetcode.com/problems/two-sum/) | |
| 2 | Contains Duplicate | 🟢 Easy | [contains-duplicate](https://leetcode.com/problems/contains-duplicate/) | |
| 3 | Valid Anagram | 🟢 Easy | [valid-anagram](https://leetcode.com/problems/valid-anagram/) | |
| 4 | Majority Element | 🟢 Easy | [majority-element](https://leetcode.com/problems/majority-element/) | |
| 5 | Group Anagrams | 🟡 Medium | [group-anagrams](https://leetcode.com/problems/group-anagrams/) | |
| 6 | Top K Frequent Elements | 🟡 Medium | [top-k-frequent-elements](https://leetcode.com/problems/top-k-frequent-elements/) | |
| 7 | Longest Consecutive Sequence | 🟡 Medium | [longest-consecutive-sequence](https://leetcode.com/problems/longest-consecutive-sequence/) | |
| 8 | Subarray Sum Equals K | 🟡 Medium | [subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/) | |

**Mastery test:** Can you explain when a HashMap beats sorting and when a Set is enough? Can you combine prefix sum + HashMap for a subarray-count problem?

---

### 2. Two Pointers

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★★ | 8–12 h | Arrays, sorting, comparison logic |

**Recognition trigger:** Sorted array/string, pair/triplet search, opposite ends, in-place filtering, or a problem that can avoid nested loops.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Valid Palindrome | 🟢 Easy | [valid-palindrome](https://leetcode.com/problems/valid-palindrome/) | |
| 2 | Two Sum II – Input Array Is Sorted | 🟡 Medium | [two-sum-ii-input-array-is-sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | |
| 3 | Sort Colors | 🟡 Medium | [sort-colors](https://leetcode.com/problems/sort-colors/) | |
| 4 | Container With Most Water | 🟡 Medium | [container-with-most-water](https://leetcode.com/problems/container-with-most-water/) | |
| 5 | 3Sum | 🟡 Medium | [3sum](https://leetcode.com/problems/3sum/) | |
| 6 | Trapping Rain Water | 🔴 Hard | [trapping-rain-water](https://leetcode.com/problems/trapping-rain-water/) | |

**Mastery test:** Can you explain exactly *why* a pointer moves left or right, rather than saying "because it works"?

---

### 3. Prefix Sum

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★☆ | 5–8 h | Arrays, cumulative sums, HashMap |

**Recognition trigger:** Repeated range sums, subarray totals, or converting repeated O(n) range calculations into O(1) after preprocessing.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Running Sum of 1d Array | 🟢 Easy | [running-sum-of-1d-array](https://leetcode.com/problems/running-sum-of-1d-array/) | |
| 2 | Range Sum Query – Immutable | 🟢 Easy | [range-sum-query-immutable](https://leetcode.com/problems/range-sum-query-immutable/) | |
| 3 | Product of Array Except Self | 🟡 Medium | [product-of-array-except-self](https://leetcode.com/problems/product-of-array-except-self/) | |
| 4 | Subarray Sum Equals K 🔁 | 🟡 Medium | [subarray-sum-equals-k](https://leetcode.com/problems/subarray-sum-equals-k/) | |

**Mastery test:** Can you turn a repeated range computation into preprocessing + O(1) query, and combine prefix sums with a HashMap?

---

## Phase 2 — Window + Search

### 4. Sliding Window

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★★ | 10–14 h | Arrays/strings, HashMap/HashSet, Two Pointers |

**Recognition trigger:** Contiguous subarray/substring; asks for longest, shortest, maximum, minimum, count, or a window satisfying a condition.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Maximum Average Subarray I | 🟢 Easy | [maximum-average-subarray-i](https://leetcode.com/problems/maximum-average-subarray-i/) | |
| 2 | Minimum Size Subarray Sum | 🟡 Medium | [minimum-size-subarray-sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | |
| 3 | Longest Substring Without Repeating Characters | 🟡 Medium | [longest-substring-without-repeating-characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | |
| 4 | Longest Repeating Character Replacement | 🟡 Medium | [longest-repeating-character-replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) | |
| 5 | Permutation in String | 🟡 Medium | [permutation-in-string](https://leetcode.com/problems/permutation-in-string/) | |
| 6 | Find All Anagrams in a String | 🟡 Medium | [find-all-anagrams-in-a-string](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | |
| 7 | Minimum Window Substring | 🔴 Hard | [minimum-window-substring](https://leetcode.com/problems/minimum-window-substring/) | |

**Mastery test:** Can you identify fixed vs variable window, define the invariant, and know when to shrink?

---

### 5. Binary Search

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★★ | 10–14 h | Sorted arrays, inequalities, basic Big-O |

**Recognition trigger:** Sorted/monotonic search space, **or** you can ask: *"If I guess an answer X, can I efficiently tell whether X is feasible?"*

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Binary Search | 🟢 Easy | [binary-search](https://leetcode.com/problems/binary-search/) | |
| 2 | Search Insert Position | 🟢 Easy | [search-insert-position](https://leetcode.com/problems/search-insert-position/) | |
| 3 | Find First and Last Position of Element in Sorted Array | 🟡 Medium | [find-first-and-last-position-of-element-in-sorted-array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) | |
| 4 | Find Minimum in Rotated Sorted Array | 🟡 Medium | [find-minimum-in-rotated-sorted-array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) | |
| 5 | Search in Rotated Sorted Array | 🟡 Medium | [search-in-rotated-sorted-array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | |
| 6 | Koko Eating Bananas | 🟡 Medium | [koko-eating-bananas](https://leetcode.com/problems/koko-eating-bananas/) | |
| 7 | Capacity To Ship Packages Within D Days | 🟡 Medium | [capacity-to-ship-packages-within-d-days](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) | |

**Mastery test:** Can you write classic binary search without off-by-one bugs, and identify a monotonic feasibility function for answer-search?

---

### 6. Stack + Monotonic Stack

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★★ | 8–12 h | Stack, arrays, loops |

**Recognition trigger:** Nested/matching symbols, undo behaviour, next/previous greater or smaller, or maintaining candidates in monotonic order.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Valid Parentheses | 🟢 Easy | [valid-parentheses](https://leetcode.com/problems/valid-parentheses/) | |
| 2 | Next Greater Element I | 🟢 Easy | [next-greater-element-i](https://leetcode.com/problems/next-greater-element-i/) | |
| 3 | Min Stack | 🟡 Medium | [min-stack](https://leetcode.com/problems/min-stack/) | |
| 4 | Evaluate Reverse Polish Notation | 🟡 Medium | [evaluate-reverse-polish-notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | |
| 5 | Daily Temperatures | 🟡 Medium | [daily-temperatures](https://leetcode.com/problems/daily-temperatures/) | |
| 6 | Largest Rectangle in Histogram | 🔴 Hard | [largest-rectangle-in-histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | |

**Mastery test:** Can you identify when a monotonic stack eliminates repeated scanning, and state what the stack represents?

---

## Phase 3 — Pointers + Trees

### 7. Linked List

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★☆ | 8–12 h | Classes/objects, references, while loops |

**Recognition trigger:** Node manipulation; reverse, merge, cycle, middle, kth-from-end, reorder, or pointer movement.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Reverse Linked List | 🟢 Easy | [reverse-linked-list](https://leetcode.com/problems/reverse-linked-list/) | |
| 2 | Merge Two Sorted Lists | 🟢 Easy | [merge-two-sorted-lists](https://leetcode.com/problems/merge-two-sorted-lists/) | |
| 3 | Linked List Cycle | 🟢 Easy | [linked-list-cycle](https://leetcode.com/problems/linked-list-cycle/) | |
| 4 | Remove Nth Node From End of List | 🟡 Medium | [remove-nth-node-from-end-of-list](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | |
| 5 | Reorder List | 🟡 Medium | [reorder-list](https://leetcode.com/problems/reorder-list/) | |
| 6 | Merge k Sorted Lists | 🔴 Hard | [merge-k-sorted-lists](https://leetcode.com/problems/merge-k-sorted-lists/) | |

**Mastery test:** Can you reverse, merge, detect cycles, and use fast/slow + dummy nodes without pointer confusion?

---

### 8. Trees — DFS / Recursion

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★★ | 12–16 h | Recursion, stacks, binary tree terminology |

**Recognition trigger:** Hierarchical data; the answer can be built from left/right subtree results — paths, depth, diameter, ancestor, or subtree properties.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Maximum Depth of Binary Tree | 🟢 Easy | [maximum-depth-of-binary-tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | |
| 2 | Invert Binary Tree | 🟢 Easy | [invert-binary-tree](https://leetcode.com/problems/invert-binary-tree/) | |
| 3 | Diameter of Binary Tree | 🟢 Easy | [diameter-of-binary-tree](https://leetcode.com/problems/diameter-of-binary-tree/) | |
| 4 | Balanced Binary Tree | 🟢 Easy | [balanced-binary-tree](https://leetcode.com/problems/balanced-binary-tree/) | |
| 5 | Validate Binary Search Tree | 🟡 Medium | [validate-binary-search-tree](https://leetcode.com/problems/validate-binary-search-tree/) | |
| 6 | Lowest Common Ancestor of a Binary Tree | 🟡 Medium | [lowest-common-ancestor-of-a-binary-tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | |
| 7 | Binary Tree Maximum Path Sum | 🔴 Hard | [binary-tree-maximum-path-sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | |

**Mastery test:** Can you define what your recursive function returns and combine left/right results correctly?

---

### 9. Tree BFS / Level Order

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★☆ | 5–8 h | Queue, trees, BFS idea |

**Recognition trigger:** Level-by-level processing, minimum number of edges/steps in an unweighted structure, or closest level.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Average of Levels in Binary Tree | 🟢 Easy | [average-of-levels-in-binary-tree](https://leetcode.com/problems/average-of-levels-in-binary-tree/) | |
| 2 | Minimum Depth of Binary Tree | 🟢 Easy | [minimum-depth-of-binary-tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/) | |
| 3 | Binary Tree Level Order Traversal | 🟡 Medium | [binary-tree-level-order-traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | |
| 4 | Binary Tree Right Side View | 🟡 Medium | [binary-tree-right-side-view](https://leetcode.com/problems/binary-tree-right-side-view/) | |

**Mastery test:** Can you process a tree one level at a time and track queue boundaries cleanly?

---

## Phase 4 — Graphs + Heaps

### 10. Graph DFS / BFS (incl. Topological Sort)

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★★ | 14–18 h | Arrays, recursion/queue, adjacency list, visited set |

**Recognition trigger:** Nodes + edges, connected components, reachability, grids, shortest path in an unweighted graph, or infection/spread.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Number of Islands | 🟡 Medium | [number-of-islands](https://leetcode.com/problems/number-of-islands/) | |
| 2 | Number of Connected Components in an Undirected Graph | 🟡 Medium | [number-of-connected-components-in-an-undirected-graph](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) | |
| 3 | Clone Graph | 🟡 Medium | [clone-graph](https://leetcode.com/problems/clone-graph/) | |
| 4 | Rotting Oranges | 🟡 Medium | [rotting-oranges](https://leetcode.com/problems/rotting-oranges/) | |
| 5 | Pacific Atlantic Water Flow | 🟡 Medium | [pacific-atlantic-water-flow](https://leetcode.com/problems/pacific-atlantic-water-flow/) | |
| 6 | Graph Valid Tree | 🟡 Medium | [graph-valid-tree](https://leetcode.com/problems/graph-valid-tree/) | |
| 7 | Course Schedule *(topological sort)* | 🟡 Medium | [course-schedule](https://leetcode.com/problems/course-schedule/) | |

**Mastery test:** Can you build adjacency/visited structures and choose DFS vs BFS based on the question?

---

### 11. Heap / Priority Queue

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★☆ | 8–12 h | Arrays, sorting, Comparator, basic tree/heap concept |

**Recognition trigger:** Top K, kth largest/smallest, repeatedly needing the current min/max, merging sorted streams, or dynamic median.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Kth Largest Element in an Array | 🟡 Medium | [kth-largest-element-in-an-array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | |
| 2 | K Closest Points to Origin | 🟡 Medium | [k-closest-points-to-origin](https://leetcode.com/problems/k-closest-points-to-origin/) | |
| 3 | Top K Frequent Elements 🔁 | 🟡 Medium | [top-k-frequent-elements](https://leetcode.com/problems/top-k-frequent-elements/) | |
| 4 | Merge k Sorted Lists 🔁 | 🔴 Hard | [merge-k-sorted-lists](https://leetcode.com/problems/merge-k-sorted-lists/) | |
| 5 | Find Median from Data Stream | 🔴 Hard | [find-median-from-data-stream](https://leetcode.com/problems/find-median-from-data-stream/) | |

**Mastery test:** Can you recognise Top-K / kth / continuous min-max and choose min-heap vs max-heap?

---

## Phase 5 — Intervals, Greedy + Backtracking

### 12. Intervals

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★☆ | 5–8 h | Arrays, sorting, comparison |

**Recognition trigger:** Ranges, meetings, schedules, overlaps, merging or selecting non-overlapping intervals.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Merge Intervals | 🟡 Medium | [merge-intervals](https://leetcode.com/problems/merge-intervals/) | |
| 2 | Insert Interval | 🟡 Medium | [insert-interval](https://leetcode.com/problems/insert-interval/) | |
| 3 | Non-overlapping Intervals | 🟡 Medium | [non-overlapping-intervals](https://leetcode.com/problems/non-overlapping-intervals/) | |
| 4 | Meeting Rooms II | 🟡 Medium | [meeting-rooms-ii](https://leetcode.com/problems/meeting-rooms-ii/) | |

**Mastery test:** Can you sort intervals and explain the exact overlap condition and greedy choice?

---

### 13. Greedy

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★☆ | 8–12 h | Arrays, sorting, basic proof/reasoning |

**Recognition trigger:** A locally optimal decision can be made while maintaining an invariant; often asks for the minimum/maximum number of moves or resources.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Best Time to Buy and Sell Stock | 🟢 Easy | [best-time-to-buy-and-sell-stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | |
| 2 | Jump Game | 🟡 Medium | [jump-game](https://leetcode.com/problems/jump-game/) | |
| 3 | Jump Game II | 🟡 Medium | [jump-game-ii](https://leetcode.com/problems/jump-game-ii/) | |
| 4 | Partition Labels | 🟡 Medium | [partition-labels](https://leetcode.com/problems/partition-labels/) | |
| 5 | Gas Station | 🟡 Medium | [gas-station](https://leetcode.com/problems/gas-station/) | |

**Mastery test:** Can you justify *why* a local choice is safe, rather than just observing that it passes the examples?

---

### 14. Backtracking

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★☆ | 10–14 h | Recursion, arrays/lists, tree-of-choices thinking |

**Recognition trigger:** Generate all subsets/permutations/combinations, choose → explore → undo, or search through a decision tree.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Subsets | 🟡 Medium | [subsets](https://leetcode.com/problems/subsets/) | |
| 2 | Permutations | 🟡 Medium | [permutations](https://leetcode.com/problems/permutations/) | |
| 3 | Combination Sum | 🟡 Medium | [combination-sum](https://leetcode.com/problems/combination-sum/) | |
| 4 | Letter Combinations of a Phone Number | 🟡 Medium | [letter-combinations-of-a-phone-number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | |
| 5 | Word Search | 🟡 Medium | [word-search](https://leetcode.com/problems/word-search/) | |
| 6 | N-Queens | 🔴 Hard | [n-queens](https://leetcode.com/problems/n-queens/) | |

**Mastery test:** Can you draw the decision tree and identify where state must be undone?

---

## Phase 6 — Dynamic Programming

### 15. Dynamic Programming — 1D

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★★ | 12–18 h | Recursion, arrays, memoization concept |

**Recognition trigger:** Repeated overlapping subproblems + optimal substructure; ask *"what is the best answer for a smaller prefix/state?"*

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Climbing Stairs | 🟢 Easy | [climbing-stairs](https://leetcode.com/problems/climbing-stairs/) | |
| 2 | House Robber | 🟡 Medium | [house-robber](https://leetcode.com/problems/house-robber/) | |
| 3 | House Robber II | 🟡 Medium | [house-robber-ii](https://leetcode.com/problems/house-robber-ii/) | |
| 4 | Coin Change | 🟡 Medium | [coin-change](https://leetcode.com/problems/coin-change/) | |
| 5 | Decode Ways | 🟡 Medium | [decode-ways](https://leetcode.com/problems/decode-ways/) | |
| 6 | Word Break | 🟡 Medium | [word-break](https://leetcode.com/problems/word-break/) | |

**Mastery test:** Can you define `dp[i]` in one sentence before writing any recurrence?

---

### 16. Dynamic Programming — 2D / Subsequences

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★★★ | 14–20 h | 1D DP, recursion, strings, arrays |

**Recognition trigger:** Two changing dimensions/states, comparing prefixes of two sequences, grid states, or choose/skip across two dimensions.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Unique Paths | 🟡 Medium | [unique-paths](https://leetcode.com/problems/unique-paths/) | |
| 2 | Longest Increasing Subsequence | 🟡 Medium | [longest-increasing-subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | |
| 3 | Partition Equal Subset Sum | 🟡 Medium | [partition-equal-subset-sum](https://leetcode.com/problems/partition-equal-subset-sum/) | |
| 4 | Longest Common Subsequence | 🟡 Medium | [longest-common-subsequence](https://leetcode.com/problems/longest-common-subsequence/) | |
| 5 | Edit Distance | 🟡 Medium | [edit-distance](https://leetcode.com/problems/edit-distance/) | |

**Mastery test:** Can you define a two-dimensional state such as `dp[i][j]` and explain transitions from smaller states?

---

## Phase 7 — Polish

### 17. Bit Manipulation

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★★☆☆ | 4–6 h | Binary numbers, bitwise operators |

**Recognition trigger:** XOR cancellation, parity, masks, powers of two, or compact state representation.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Single Number | 🟢 Easy | [single-number](https://leetcode.com/problems/single-number/) | |
| 2 | Number of 1 Bits | 🟢 Easy | [number-of-1-bits](https://leetcode.com/problems/number-of-1-bits/) | |
| 3 | Missing Number | 🟢 Easy | [missing-number](https://leetcode.com/problems/missing-number/) | |
| 4 | Counting Bits | 🟢 Easy | [counting-bits](https://leetcode.com/problems/counting-bits/) | |
| 5 | Reverse Bits | 🟢 Easy | [reverse-bits](https://leetcode.com/problems/reverse-bits/) | |

**Mastery test:** Can you explain XOR cancellation, bit masks, shifts, and common power-of-two checks?

---

### 18. Trie

| Interview value | Est. time | Prerequisites |
|---|---|---|
| ★★☆☆☆ | 5–8 h | Trees, strings, HashMap/arrays |

**Recognition trigger:** Prefix queries, dictionary words, autocomplete-like operations, or many strings sharing prefixes.

| # | Problem | Difficulty | Link | Done |
|---|---|---|---|---|
| 1 | Implement Trie (Prefix Tree) | 🟡 Medium | [implement-trie-prefix-tree](https://leetcode.com/problems/implement-trie-prefix-tree/) | |
| 2 | Design Add and Search Words Data Structure | 🟡 Medium | [design-add-and-search-words-data-structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | |
| 3 | Word Search II | 🔴 Hard | [word-search-ii](https://leetcode.com/problems/word-search-ii/) | |

**Mastery test:** Can you explain why a Trie makes prefix operations proportional to word length rather than scanning every word?

---

### After the 18 patterns

Once first-pass coverage is done:

1. **Mixed medium problems** — solve without topic labels so recognition works on its own.
2. **Interview sets + mock interviews** — timed, with spoken explanation.
3. **Revision** — keep re-solving important problems on the 1d / 7d / 30d cycle.

---

## Pattern Recognition Cheat Sheet

| If the problem says / feels like… | First pattern to consider |
|---|---|
| Fast lookup, duplicates, frequency, pair matching | HashMap / HashSet |
| Sorted array + pair/triplet / opposite ends | Two Pointers |
| Contiguous subarray/substring + longest/shortest/count | Sliding Window |
| Sorted or monotonic answer space | Binary Search |
| Matching brackets / next greater / previous smaller | Stack / Monotonic Stack |
| Node pointers / reverse / cycle / kth from end | Linked List + Fast/Slow |
| Tree + answer from children | DFS / Recursion |
| Tree + level / min steps | BFS / Queue |
| Grid / connected components / reachability | Graph DFS/BFS |
| Top K / kth / repeated min-max | Heap |
| Meetings / ranges / overlaps | Intervals |
| Local best choice seems safely extendable | Greedy |
| All possible choices / subsets / permutations | Backtracking |
| Repeated subproblems + best answer | Dynamic Programming |
| Repeated range sums / subarray totals | Prefix Sum |
| XOR / masks / parity / bit state | Bit Manipulation |
| Prefix search across many strings | Trie |

> **When two patterns seem plausible**, write down the brute-force shape first. The optimisation usually reveals the right pattern:
> - repeated search → **hashing**
> - repeated contiguous work → **window / prefix sum**
> - ordered search space → **binary search**
> - repeated candidate comparisons → **heap / monotonic stack**
> - overlapping subproblems → **DP**

---

## Readiness Metrics

Use these instead of problem count.

| Metric | Green zone |
|---|---|
| Pattern recognition | ≥80% of mixed problems mapped to a likely pattern within ~5 min |
| Implementation | Most Easy/Medium canonical problems coded cleanly without looking up syntax |
| Complexity | Can state and justify time + space complexity |
| Recovery | After forgetting the code, can reconstruct the approach from the invariant/state |
| Variation transfer | Can solve at least one unfamiliar variation after mastering a canonical problem |
| Interview speed | A typical Medium meaningfully progressed within 30–40 min |

### Expected cumulative time

| Milestone | At 1 h/day | At 1.5 h/day | Likely capability if consistent |
|---|---|---|---|
| 30 days | 30 h | 45 h | Foundations + several Tier-1 patterns |
| 90 days | 90 h | 135 h | Strong core foundation; many common interview patterns |
| 180 days | 180 h | 270 h | First-pass coverage of most of the roadmap + revision |
| 270 days | 270 h | 405 h | Mixed-problem pattern recognition much stronger |
| 365 days | 365 h | 548 h | Serious interview depth, if paired with CS fundamentals/projects |

---

## Placement Readiness Checklist

| Area | Target before applying |
|---|---|
| DSA patterns | Identify common patterns without being told the topic |
| Easy problems | Usually solve independently in ~10–20 min |
| Medium problems | Meaningful progress in ~30–40 min; explain trade-offs |
| Revision | Re-solve important problems after 1–4 weeks |
| Java | Collections, Comparator, PriorityQueue, StringBuilder, arrays, recursion, custom classes |
| OOP | Abstraction, encapsulation, inheritance, polymorphism, common design choices |
| DBMS / SQL | Joins, indexes, normalisation basics, transactions, isolation, common queries |
| OS | Processes/threads, scheduling, memory/virtual memory, synchronisation basics |
| Networks | HTTP/HTTPS, TCP/UDP, DNS, latency, request/response basics |
| Projects | At least one substantial deployed project you can defend technically |
| Communication | Explain the approach before coding; discuss complexity and edge cases |

> DSA is one component of placement success. Fundamentals, projects, resume, communication and interview performance matter too.
