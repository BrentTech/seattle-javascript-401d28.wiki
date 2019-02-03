# Props & State
## Summary
State can be anything, and many React components use State. Some examples are if a user is or isn't logged in, if a seach field has been updated, or if a model/popup is active or not. All of these can be changes in state. `setState` is the only valid way to update state after initial declaration.

If you want to pass a function to setState you can, though you may need to format it as a arrow function within the setState declaration.

Notes to remember:
* Update to a component state should be done using setState()
* You can pass an object or a function to setState()
* Pass a function when you can to update state multiple times
* Do not depend on this.state immediately after calling setState() and make use of the updater function instead.

Components can either be functional components or class components. Class components can have their own State, and should be used any time that state is required within the component. Functional components can be passed props and use them accordingly, including updating the parent components state IF given the ability to do so (pass an update State function as a prop to the child component).

### Resources
- [setState Explained](https://css-tricks.com/understanding-react-setstate/)
- [Functional vs. Class Components](https://medium.com/@Zwenza/functional-vs-class-components-in-react-231e3fbd7108)
- [Handling Events](https://reactjs.org/docs/handling-events.html)
- [Forms](https://reactjs.org/docs/forms.html)

#### Bookmark
- [Components and Props](https://reactjs.org/docs/state-and-lifecycle.html)