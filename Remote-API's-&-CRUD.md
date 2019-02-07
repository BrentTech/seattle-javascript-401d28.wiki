# Remote API's & CRUD
## Summary
By default actions in Redux are dispatched synchronously, which is an issue if your application needs to interact with any API. This is where Redux Thunk comes into the picture. In CS a Thunk is a programming concept where a function is used to delay the evaluation of an operation. Redux Thunk is a middleware that gives you the ability to call an action that returns a function, instead of an object. That function receives the store’s dispatch method, which is then used to dispatch regular synchronous actions inside the body of the function once the asynchronous operations have completed.

For full CRUD operations the link below gives a buildout of a reddit headline fetching app that uses the operations.

### Resources
- [Async Actions](https://redux.js.org/advanced/async-actions)
- [Redux Thunk](https://alligator.io/redux/redux-thunk/)
- [Suspense](https://blog.logrocket.com/async-rendering-in-react-with-suspense-5d0eaac886c8)
- [Dan Abramov on Suspense](https://www.youtube.com/watch?v=6g3g0Q_XVb4)

### Bookmarks
- [Thunk Middleware](https://github.com/reduxjs/redux-thunk)

### Resource for Remote CRUD
- [Redux Reddit Example](https://redux.js.org/advanced/example-reddit-api)