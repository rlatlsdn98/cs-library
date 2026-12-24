# Data structures and algorithms [자료 구조와 알고리즘]

Start with sections 1-4. Check off a topic when you can trace an example, explain why the algorithm works and estimate its time and space costs.

## 1. Algorithm analysis

- [ ] Input size and operation counts
- [ ] Time and auxiliary space complexity
- [ ] Big O, Big Ω and Big Θ
- [ ] Best, worst and average cases
- [ ] Amortized cost of growing a dynamic array

**Try it:** A full array doubles its capacity before the next insertion. Starting with capacity 1, how many existing elements are copied during 9 insertions?

## 2. Arrays, strings and linked lists

- [ ] Indexing, traversal and slicing
- [ ] Dynamic arrays and resizing
- [ ] Singly and doubly linked lists
- [ ] Insertion and deletion at the head, middle and tail
- [ ] Two pointers and sliding windows

**Try it:** Draw the links before and after reversing a three-node list. Which reference must you save before changing each link?

## 3. Stacks, queues and deques

- [ ] Last-in, first-out and first-in, first-out access
- [ ] Array and linked implementations
- [ ] Circular buffers and wraparound
- [ ] Double-ended queues and monotonic queues

**Try it:** Use a stack to check `([)]`. At which character can you first tell that the brackets are mismatched?

## 4. Searching

- [ ] Linear search and early termination
- [ ] Binary search on sorted arrays
- [ ] Loop invariants and interval boundaries
- [ ] Lower and upper bounds with duplicate keys

**Try it:** Compare linear and binary search by counting comparisons. Search for 14 and then 9 in `[2, 4, 6, 8, 10, 12, 14]`. Count each inspected element once.

## 5. Hash tables, sets and maps

- [ ] Keys, values and equality
- [ ] Hash functions and bucket selection
- [ ] Collision resolution by chaining and open addressing
- [ ] Load factor, resizing and expected lookup cost

**Try it:** Insert 7, 12 and 17 into five empty buckets using `key % 5`. Draw the table after each insertion using linear probing.

## 6. Recursion and divide and conquer

- [ ] Base cases and progress toward termination
- [ ] Call stacks and recursion depth
- [ ] Splitting a problem and combining results
- [ ] Recurrence relations and recursion trees

**Try it:** Split an eight-element array into halves until each part has one element. Count the calls at each depth, including the initial call.

## 7. Sorting

- [ ] Insertion, selection and bubble sort
- [ ] Merge sort and merging sorted runs
- [ ] Quicksort and pivot selection
- [ ] Stability and in-place sorting
- [ ] Counting sort and radix sort

**Try it:** Sort `[(2, A), (1, B), (2, C)]` by number. Which record must come first among the ties if the sort is stable?

## 8. Trees and binary search trees

- [ ] Roots, children, leaves, depth and height
- [ ] Preorder, inorder, postorder and level-order traversal
- [ ] Binary search tree lookup, insertion and deletion
- [ ] Balanced trees and rotations
- [ ] Tries and prefix lookup

**Try it:** Insert 1 through 7 in ascending order into an empty binary search tree without rebalancing. Find an insertion order that minimizes the height.

## 9. Heaps and priority queues

- [ ] Min-heaps, max-heaps and the heap property
- [ ] Array representation of complete binary trees
- [ ] Sift-up, sift-down and bottom-up heap construction
- [ ] Heapsort and top-k selection

**Try it:** Keep the three largest values seen so far in a min-heap. Trace the heap for `[4, 8, 1, 6, 9]`. Why is the root useful?

## 10. Graph representation and traversal

- [ ] Directed, undirected and weighted graphs
- [ ] Adjacency lists and adjacency matrices
- [ ] Breadth-first and depth-first search
- [ ] Connected components and cycle detection
- [ ] Topological sorting of directed acyclic graphs

**Try it:** Given edges A → C, B → C and C → D, list all valid topological orders. What changes if you add D → A?

## 11. Shortest paths and minimum spanning trees

- [ ] Breadth-first search for unweighted shortest paths
- [ ] Dijkstra’s algorithm for nonnegative edge weights
- [ ] Bellman–Ford and reachable negative cycles
- [ ] Disjoint sets, path compression and union by rank
- [ ] Kruskal’s and Prim’s algorithms

**Try it:** Draw an undirected triangle with weights AB = 2, BC = 2 and AC = 3. Compare the shortest path from A to C with the path in a minimum spanning tree.

## 12. Greedy algorithms, backtracking and dynamic programming

- [ ] Greedy choices and exchange arguments
- [ ] Backtracking, constraints and pruning
- [ ] Overlapping subproblems and optimal substructure
- [ ] State definitions, transitions and base cases
- [ ] Memoization, tabulation and solution reconstruction

**Try it:** Make 6 using the fewest coins from unlimited supplies of 1, 3 and 4. Compare taking the largest possible coin first with solving every amount from 0 through 6.

## Where to go next

- For databases, revisit sorted searches, hash tables and balanced trees.
- For operating systems, practice scheduling with queues and priority queues.
- For networks, compare shortest-path algorithms on weighted graphs.

[All subjects](../README.md)
