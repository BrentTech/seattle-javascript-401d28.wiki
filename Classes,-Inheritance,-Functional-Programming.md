# Classes, Inheritance, & Functional Programming

## Summary
It is important to know how JS's native inheritance works. If JS you can create and inherit from objects without classes and class inheritance. This is extremely powerful and versatile. 
* Delegation / Differential Inheritance: A delegate prototype is an object that serves as a base for another object. When an object inherits from a delegate prototype it is passed a reference to that prototype. When accessing a property you will continue up the prototype chain until you reach the Object.prototype. Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances. A major drawback to this is that it is not very good for storing state.
* Concatenative Inheritance / Cloning / Mixins: This is the process of copying properties from one object to another and not retaining a reference between the two. In ES6 this is typically done with Object.assign(). This is a very powerful method of inheritance, but can also be heavier memory usage.
* Functional Inheritance: Using factory functions and adding on new properties using concatenative inheritance. The primary benefit of this method it is allows functions to encapsulate private data, enforcing private state. You are than able to access attributes using privileged methods.

##### Functional Programming
Functional Programming is a style of writing programs by simply composting a set of functions. It is using abstraction and basic assumptions about the user (other engineers) knowledge to create more clever and readable code. Basically, you create many small, reusable, functions that can be used together.


### Resources:
- [Inheritance](https://medium.com/javascript-scene/3-different-kinds-of-prototypal-inheritance-es6-edition-32d777fa16c9)
- [You Don't Know JS - Functional Programming](https://github.com/getify/You-Dont-Know-JS/tree/master/this%20%26%20object%20prototypes)
- [Eloquent JS - Functional Programming (Chapter 6)](https://eloquentjavascript.net/1st_edition/chapter6.html)
- [Functional Programming in JS](https://medium.freecodecamp.org/functional-programming-in-js-with-practical-examples-part-1-87c2b0dbc276)
- [MDN New](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/new)
- [MDN Inheritance and Prototype Chain](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)
- [MDN This](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
- [Javascript Context](https://www.youtube.com/watch?v=fjJoX9F_F5g)
- [Node Error Docs](https://nodejs.org/dist/latest-v6.x/docs/api/errors.html)
- [Node Object Prototype](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/prototype)
- [MDN Class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)