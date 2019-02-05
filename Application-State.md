# Application State
## Summary

> Redux is a predictable state container for JavaScript apps.

As you develop React apps you may find that having State maintained in a top component becomes too cumbersome. With Redux we can create a Store and wrap out around the top level component using the Provider method available to us through Redux. The Store is where we will maintain state, and have it changed by the Reducers and Actions. These functions VERY similar to Event Emitters. These are all wired by in your components using the mapStateToProps and mapDispatchToProps functions. What these do is bring the global state in that is maintained by the Store and maps them to the components props. So that you can than able to used them by calling props.

### Resources
- [Worlds Easiest Guide to Redux](https://medium.freecodecamp.org/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6)
- [Testing with Redux and Enzyme](https://medium.com/netscape/testing-a-react-redux-app-using-jest-and-enzyme-b349324803a9)
- [Testing Reducers](https://medium.com/@netxm/testing-redux-reducers-with-jest-6653abbfe3e1)
- [Abramov Tutorials](https://egghead.io/courses/getting-started-with-redux)

#### Bookmark
- [Redux Docs](https://redux.js.org/)
- [Enzyme-Redux](https://www.npmjs.com/package/enzyme-redux)
- [Middleware Tests with a Mock Store](https://github.com/codefellows/seattle-javascript-401n4/blob/master/lectures/36-asynchronous-actions/demos/todo/client/src/app/middleware/__test__/reporter.test.js)