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

### Notes from class
The root is the "top", but more accurately it is the node you are looking at.
Edges are links/connections. Binary Trees have .left and .right. Height is determined by the max number of edges on a path. Depth is calculated by the number of edges from the node you are on to the root. A balanced tree: it has a height on the right and left side that are within 1 of each other. It is important, and more important as we get to other data structures.

recursion
```
function addTheRidiculousWay(a, b) {
  if (b === 0) { return a; }
  return addTheRidiculousWay(a + 1, b - 1);
}

console.log(addTheRidiculousWay(3, 4)) // 7
```
```
'use strict';

class Node {
  constructor(value){
    this.value = value;
    this.left = null;
    this.right = null;
  }
}

module.exports = Node;
```
```
'use strict';

const Node = require('./node.js');

class Tree {
  constructor() {
    this.root = null;
  }

  preOrder() {
    let nodes = [];
    let _walk = (node) => {
      nodes.push(node.value);
      if (node.left) { _walk(node.left); }
      if (node.right) { _walk(node.right); }
    };
    _walk(this.root);
    return nodes;
  }

  inOrder() {
    let nodes = [];
    let _walk = (node) => {
      if (node.left) { _walk(node.left); }
      nodes.push(node.value);
      if (node.right) { _walk(node.right); }
    };
    _walk(this.root);
    return nodes;
  }

  preOrder() {
    let nodes = [];
    let _walk = (node) => {
      if (node.left) { _walk(node.left); }
      if (node.right) { _walk(node.right); }
      nodes.push(node.value);
    };
    _walk(this.root);
    return nodes;
  }


}

module.exports = Tree;
```

### Resources
- [Trees!](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html)