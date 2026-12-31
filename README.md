# DSA roadmap: 13 weeks, one topic a week

A simple plan to learn data structures and algorithms in Python and still remember them later. You need basic Python and 15 to 25 minutes a day, Monday to Friday.

The order follows the book *Grokking Algorithms* (2nd edition) by Aditya Bhargava. The videos and articles are free. The book is optional.

**The main idea:** solving a problem once is not enough. Solve it again from a blank page.

## The week

| Day | What to do |
|---|---|
| Mon | Watch one video. Write 5 lines in your own words: what it is, when to use it, time cost, one trap, one example |
| Tue | Solve problem 1 |
| Wed | Redo problem 1 from a blank page, then solve problem 2 |
| Thu | Redo problem 2 from a blank page, then solve problem 3 |
| Fri | Redo problem 3, then problem 1 again |
| Next Tue | Redo problem 1 one more time |

Stuck for 15 minutes? Take one hint, not the full solution. Redo the problem the next day.

## 7 steps for every problem

1. **Understand:** say the problem in your own words and write 1 or 2 small examples.
2. **Brute force:** write the simple way in numbered steps.
3. **Pattern:** what repeats or is wasted?
4. **Better steps:** 4 to 6 steps using the pattern.
5. **Dry run:** trace the steps on a small example. Check empty, one item and duplicates.
6. **Code it.**
7. **Save:** write down the steps and the pattern name.

## Checklist

- [ ] Week 1: Searching and arrays
- [ ] Week 2: Linked lists
- [ ] Week 3: Recursion and stacks
- [ ] Week 4: Sorting
- [ ] Week 5: Hashing and strings
- [ ] Week 6: Graphs and queues
- [ ] Week 7: Trees, DFS and tries
- [ ] Week 8: Binary search trees
- [ ] Week 9: Heaps and shortest path
- [ ] Week 10: Greedy and intervals
- [ ] Week 11: Dynamic programming
- [ ] Week 12: Top K problems
- [ ] Week 13: Bits and review

## The 13 weeks

### Week 1: Searching and arrays

- **Book:** Ch 1 and first half of Ch 2
- **Learn:** [Video](https://www.youtube.com/watch?v=T76E09hnEuo) · [Arrays](https://www.geeksforgeeks.org/dsa/array-data-structure-guide/)
- **Topics:** Big O, linear and binary search, two pointers
- **Python to know:** `range`, slicing, `enumerate`, `a, b = b, a`
- **Problems:** [Binary Search](https://leetcode.com/problems/binary-search/) · [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) · [Reverse String](https://leetcode.com/problems/reverse-string/)

### Week 2: Linked lists

- **Book:** Second half of Ch 2
- **Learn:** [WilliamFiset playlist](https://www.youtube.com/playlist?list=PLDV1Zeh2NRsB6SWUrDFW2RmDotAfPbeHu)
- **Topics:** Nodes, dummy node, fast and slow pointers, reversing
- **Python to know:** `class`, `__init__`, `self`, `None`
- **Problems:** [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) · [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) · [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)

### Week 3: Recursion and stacks

- **Book:** Ch 3
- **Learn:** [freeCodeCamp, DSA visually](https://www.youtube.com/watch?v=RpLnQnurpLY)
- **Topics:** Base case, call stack, stack problems
- **Python to know:** list as a stack, `functools.cache`
- **Problems:** [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) · [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) · [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/)

### Week 4: Sorting

- **Book:** Ch 4
- **Learn:** [Abdul Bari playlist](https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O)
- **Topics:** Merge sort, quicksort, stable sorting
- **Python to know:** `sorted`, `list.sort`, `key=lambda`
- **Problems:** [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) · [Sort Array By Parity](https://leetcode.com/problems/sort-array-by-parity/) · [Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/)

### Week 5: Hashing and strings

- **Book:** Ch 5
- **Learn:** [Hash tables in 13 minutes](https://www.youtube.com/watch?v=FsfRsGFHuv4) · [Hashing](https://www.geeksforgeeks.org/dsa/hashing-data-structure/)
- **Topics:** Hash map, set, counting, collisions
- **Python to know:** `dict`, `set`, `Counter`, `defaultdict`
- **Problems:** [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) · [Valid Anagram](https://leetcode.com/problems/valid-anagram/) · [Two Sum](https://leetcode.com/problems/two-sum/)

### Week 6: Graphs and queues

- **Book:** Ch 6
- **Learn:** [WilliamFiset playlist](https://www.youtube.com/playlist?list=PLDV1Zeh2NRsB6SWUrDFW2RmDotAfPbeHu) · [W3Schools DSA](https://www.w3schools.com/dsa/)
- **Topics:** Breadth-first search, grids, visited set
- **Python to know:** `collections.deque`, direction tuples
- **Problems:** [Flood Fill](https://leetcode.com/problems/flood-fill/) · [Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/) · [Number of Islands](https://leetcode.com/problems/number-of-islands/)

### Week 7: Trees, DFS and tries

- **Book:** Ch 7
- **Learn:** [Rob Edwards playlist](https://www.youtube.com/playlist?list=PLpPXw4zFa0uKKhaSz87IowJnOTzh9tiBk)
- **Topics:** Tree traversals, depth-first search, tries
- **Python to know:** recursion that returns a value, `None` checks
- **Problems:** [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) · [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) · [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)

### Week 8: Binary search trees

- **Book:** Ch 8
- **Learn:** [WilliamFiset playlist](https://www.youtube.com/playlist?list=PLDV1Zeh2NRsB6SWUrDFW2RmDotAfPbeHu)
- **Topics:** BST rules, balanced trees, lowest common ancestor
- **Python to know:** `float('-inf')`, helper functions
- **Problems:** [Lowest Common Ancestor of a BST](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) · [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) · [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/)

### Week 9: Heaps and shortest path

- **Book:** Ch 9
- **Learn:** [Abdul Bari playlist](https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O)
- **Topics:** Priority queue, Dijkstra, union find
- **Python to know:** `heapq`, tuples in a heap, `float('inf')`
- **Problems:** [Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) · [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) · [Network Delay Time](https://leetcode.com/problems/network-delay-time/)

### Week 10: Greedy and intervals

- **Book:** Ch 10
- **Learn:** [freeCodeCamp, DSA patterns](https://www.youtube.com/watch?v=Z_c4byLrNBU)
- **Topics:** Greedy choice, sorting intervals
- **Python to know:** sorting by key, unpacking
- **Problems:** [Assign Cookies](https://leetcode.com/problems/assign-cookies/) · [Jump Game](https://leetcode.com/problems/jump-game/) · [Merge Intervals](https://leetcode.com/problems/merge-intervals/)

### Week 11: Dynamic programming

- **Book:** Ch 11
- **Learn:** [Tushar Roy playlist](https://www.youtube.com/playlist?list=PLrmLmBdmIlpsHaNTPP_jHHDx_os9ItYXr)
- **Topics:** Memoization, tables, knapsack
- **Python to know:** `[[0]*n for _ in range(m)]`, `@cache`
- **Problems:** [House Robber](https://leetcode.com/problems/house-robber/) · [Coin Change](https://leetcode.com/problems/coin-change/) · [Unique Paths](https://leetcode.com/problems/unique-paths/)

### Week 12: Top K problems

- **Book:** Ch 12
- **Learn:** [GeeksforGeeks DSA tutorial](https://www.geeksforgeeks.org/dsa/dsa-tutorial-learn-data-structures-and-algorithms/) (heap section)
- **Topics:** Heap of size K, quickselect
- **Python to know:** `heapq.nlargest`, `Counter.most_common`
- **Problems:** [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) · [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) · [K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/)

### Week 13: Bits and review

- **Book:** Ch 13
- **Learn:** [freeCodeCamp, DSA patterns](https://www.youtube.com/watch?v=Z_c4byLrNBU) (sliding window part)
- **Topics:** XOR, bit counting, sliding window, review
- **Python to know:** `&`, `^`, `<<`, `>>`, `bin`
- **Problems:** [Single Number](https://leetcode.com/problems/single-number/) · [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) · [Missing Number](https://leetcode.com/problems/missing-number/)

## After week 13

Pick 3 mixed problems a week. Do not look at the topic first, so you practise finding the pattern yourself.

If one week is not enough for a topic, take two. Finishing late is fine.
