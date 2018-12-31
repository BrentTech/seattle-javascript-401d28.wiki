# Async
The heart of understanding Async is thinking about the difference between parts of your program that execute Now and Later. If a user has to input something that means that part of your program is going to be executed Later (after the input), but how do you manage this time? How do you ensure that your program still arrives at expected results each time, and doesn't stumble over itself? That is what Async Programming is about.

There are many ways to tackle this issue. The 'old' way is using Callback functions. Nesting functions into one another that trigger in order after something has happened. This leads to the design known as 'callback hell' and can be VERY difficult to sort out. A better way is Promises. Promises are gaining wide support currently, and allow for a clearer style of programming. You don't need to nest functions together, but rather chain them off each other and pass the result of one function to another as needed.


## Summary

### Resources
- [FS Module Docs](https://nodejs.org/dist/latest-v6.x/docs/api/fs.html)
- [Understanding Error First Callbacks](http://fredkschott.com/post/2014/03/understanding-error-first-callbacks-in-node-js/)
- [Eloquent JS - Async (Chapter 11)](https://eloquentjavascript.net/Eloquent_JavaScript.pdf)
- [You Don't Know JS - Async](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch1.md)
- [You Don't Know JS - Callbacks](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch2.md)
- [You Don't Know JS - Promises](https://github.com/getify/You-Dont-Know-JS/blob/master/async%20%26%20performance/ch3.md)
- [MDN - Async & Await](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [Understanding Jest Mocks](https://medium.com/@rickhanlonii/understanding-jest-mocks-f0046c68e53c)
- [What the Heck is the Event Loop Anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ)
- [Mock Functions](https://jestjs.io/docs/en/mock-functions)
- [Manual Mocking](https://jestjs.io/docs/en/manual-mocks)