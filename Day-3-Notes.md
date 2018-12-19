# Day 3 Notes - JS 401

### Event Loop
This makes JS special - and actually the heart of the V8 engine.

### Hoisting
Moves the declarations of variables and functions to the top of the program

### Call Stack
Last on, first off - method JS is run in. Remember the lesson involving the sticky notes.

Every addition to the call stack blocks. This means that new code added to the stack will block everything below it.

## ASYNC
* Call-Back
* Promises
* Set Time Out
* DB Query

## Callback Queue
The callback queue is run through AFTER the Call Stack is completed. The first one is fired, and any code that is synchronous within it will be added to the Call Stack. Once that Call Stack is complete the process will repeat until the Callback Queue is empty. **UNLESS** Node decides to run multi-thread for multiple things in the Callback Queue. In that case additional Call Stacks are used.

### Callback
The relationship it has with Async code: I want you to do something, and when you're done, do this stuff... (In other words) I'm giving you a function to run when you are finished.

```
let myCallback = (data) => {
  console.log('callback got some data', data);
};

let useTheCallback = (cb) => {
  let text = 'some random text';
  console.log('Calling the callback');
  cb(text);
  console.log('Back from the callback');
};

// useTheCallback(myCallback);
```

### Error First Callback
```
let errorFirstCallback = (err,data) => {
  if(err) { throw err; }
  console.log({data});
};

let useErrorFirstCallback = (cb) => {
  let text = 'rando text';
  console.log('calling the callback');
  cb(undefined,text);
  console.log('back...');
};

useErrorFirstCallback(errorFirstCallback);
```
### ASYNC style
```
let asyncCallback = (err,data) => {
  if(err) { throw new Error(err); }
  setTimeout(
    () => console.log({data}), 500
  );
};

let useAsyncCallback = (cb) => {
  let text = 'Random Text';
  console.log('Calling Callback');
  cb(undefined, text);
  console.log('Back from callback');
};

useAsyncCallback(asyncCallback);
```
### Promises
Promises have a slightly different conversation. Instead of a Callback that the conversation is "Here you go, I trust you to handle this". Promises approach the conversation as "Here you go, but let me deal with that when you get back".

```
let task = (foo) => new Promise ( (resolve,reject) => {
  if (foo) {
    resolve({stuff});
  } else (reject('bad'));
});

task('john')
  .then( data => console.log(data) )
  .catch( console.error ); //same as "err => console.error(err)"
// the only .then parameter is what the promise resolves to. 

let stuffToDo = [];
for( let i=1, i<=10; i++) {
  stufftoDo.push( task(Math.random()) );
};
// this returns an array of promises, but is unaccessable at this time.

Promise.all( stuffToDo )
  .then( things => console.log(things) )
  .catch(console.error);
```
> 2 hardest things in programming: Cache Invalidation, Naming Things, and off-by-1 errors.
### Async - Await
```
missing - get from video
```

### Get stuff from files
```
'use strict';

const fs = require('fs');

fs.readFile( './async.js', (err,data) => {
  if(err) { throw err; }
  console.log(data.toString());

  fs.readFile('./callbacks.js', (err,data) => {
    if(err) { throw err; }
    console.log(data.toString());
  });
});
```

Read about the util library, and util.promisify. It is able to take any error first callback, and change in into a promise. It effectively maps the promise structure of (resolve, reject) over the error first callback structure of (err, data).

### Testing ASYNC code
You can test the functions and the interfaces of the functions independently. 

In tests for callbacks you can test it asynchronously. Testing callbacks requires a "done" parameter to the "it" that "done" parameter is called as a function after you run your "expect" statement. This has to be done while the callback is IN motion. Check the demo code.

In test for promises you don't need to pass a parameter to the "it". However, you do need to return the promise, and in the ".then"

### Mocking
__mocks__ is the default folder. When jest is given the command `jest.mock('fs')` it will look in that folder for a file called fs.js. The important not is that any code written after that command will always refer the real fs to the mocked version. In that mocked version you can create and export out functions that you will need to test.

The rule of thumb is that you mock out what someone else wrote, and test what you wrote.