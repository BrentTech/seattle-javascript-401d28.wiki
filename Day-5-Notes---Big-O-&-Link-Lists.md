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

