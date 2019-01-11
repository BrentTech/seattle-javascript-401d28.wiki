# Trees

## Summary

###### Common Terminology
**Node** - a node is the individual item/data that make up the data structure.
**Root** - The root is the first/top Node in a tree
**Left Child** - The node that is positioned to the left of the root
**Right Child** - The node that is positioned to the right of the root
**Edge** - The edge in a tree is the link between two nodes
**Leaf** - A leaf is the node that does not contain either a left child or a right child node.
**Height** - The height of a tree is determined by the number of edges from the root to the bottom most node.

###### Traversal Methods
Depth First
Breadth First

The most common way to traverse a tree is through recursion. We rely on the call stack to navigate back up the tree when we reach the end.

When adding nodes to a binary tree there is no real "right" place to put them. One common strategy is to fill all available children connections before creating a new leaf. This is best done using the Breadth First traversal.

Binary Search Trees do have a structure attached to them, which makes searching them O(log n)! From the root larger values are placed the to right, and smaller values to the left. Traverse this using a while loop with a simple conditional.

### Resources
- [Trees!](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html)