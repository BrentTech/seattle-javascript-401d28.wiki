# Big O & Link Lists

## Big O
This is how we measure how tough our code it. It in two ways => time complexity, or how long it will run for, and space complexity, or how much space it will utilize.

### Constant.
When you have a known thing (such as a for loop with a limiter) it will be Big O(1).

```
// O(1) - Constant Time
for( let i = 0; i < 9; i++) {
  console.log(i);
}
```

### Input.
Based on the input given the amount of time needed will equal (at most) that input.

```
// O(n) - Input Time
function doThing(n) {  
  for( let i = 0; i < n; i++) {
    console.log(i);
  }
}

doThing(10)
```

```
// O(n^2) - Input Time
function doThing(n) {  
  for( let i = 0; i < n; i++) {
    for( let j = 0; j < n; j++) {    
      console.log(i);
  }
}

doThing(10)
```

### Space Complexity
` let list = [1, 2, 3, 4, 5] // O(1) `
` let newList = [...list, 15] // O(n)


## Link Lists
{} => {} => {} => {} => {} => {}

{} <=> {} <=> {} <=> {} <=> {} <=> {}

A link list is essentially a bunch of arrays(or objects, or in C struct) of one that point to one another. This means that it can be dynamically allocated into memory.

```
// When traversing a link list a while-loop is its preferred method.

const util = require('util')

class Node {
  constructor(value) {
    this.value = value;
    this.next = null
  }
}

class LinkedList {
  constructor() {
    this.head = null;
  }

  add(value) {
    let node = new Node(value);
    if( ! this.head ) {
      this.head = node;
      return;
    }

// this is the magic - this is how we will always traverse these nodes.
    let current = head;
    while(current.next) {
      current = current.next;
    }
    
    current.next = node;
  }
}

let list = new LinkedList();
list.add('Brent');
list.add('Kristin');
list.add('Chewy');
list.add('Wicket');


console.log(util.inspect(list,{depth:10}));
```