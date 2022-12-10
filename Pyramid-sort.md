# Pyramid sort

Pyramid sort or **heap sort** algorithm uses a data structure called a heap. A heap is a binary tree that meets the rule: each leaf of a tree, that is, a node without descendants, has a depth of d or d-1 where d is the depth of the tree.  
**The basic principle** of this algorithm is based on the construction and modification of the binary tree in such a way that the maximum value is always at its root. 
Let's follow the algorithm step by step.  

## Step 1

First, let us figure out how to get a binary tree from a normal unsorted array. Everything is quite simple: starting with the zero element, we sequentially fill the tree levels from left to right, as shown in the figure below. So, the root of the tree is the zero element of the array, its descendants are the first and the second elements, and, accordingly, the descendants of the left branch are the elements 3 and 4, and for the right one are 5 and 6, and so on.  




