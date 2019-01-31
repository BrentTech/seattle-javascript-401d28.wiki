ATDD (Acceptance Test Driven Development)
* Bring users into test design process before code is started.
* Failing tests provide quick feedback on what product requirements haven't been met yet.

Hash table has, get, add.

```
class Hashmap {
  Constructor(size) {
  this.size = size;
  this.map = new Array(size);
  }

// turn the key (can be anything) into a #. That number will be 0 - size.
  hash(key) {
    return key.split('').reduce( (acc, val) => acc + v.charCodeAt(0), 0) % this.size;
  }

  set(key, value) {
    let hash = this.hash(key);
    if (!this.map[hash]) {
      this.map[hash] = [];
      this.map[hash].push({[key]:value})
    }
  }

  has(value) {
    let hash = this.hash(key);
    if (!this.map[hash]) {
      this.map[hash] = [];
      this.map[hash].push({[key]:value})
    }
  }

}

let myHash = new HashMap(6);
myHash.set('John');
myHash.set('Cathy');
myHash.set('Sach');
myHash.set('Allie');

```

Component Composition
Addition of conditional logic to render props.children and all sorts of things.

Browser Router: import {BrowserRouter} from "react-router-dom";

