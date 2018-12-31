# EDP - Event Drive Programming

## Summary
Event Drive Programming is a logical pattern that we can choose to confine our programming to in order to avoid issues of complexity and collision. A web browser is a fantastic example of event driven programming. There is an action taken, or event triggered, that causes a function to be executed. The trigger can be any number of things, and Node.js has a very useful module called EventEmitter.

This module allows for event triggers to happen anytime with an emitter. So you can chain functions off of each other based on a series of emitters, prevent certain actions or content before an emitter has fired, and all sort of other things. EventEmitter gives us more powerful ways to handle standard Event Listening/Handling in the Node ecosystem.


### Resources
- [Node Event Emitters Explained](https://medium.com/technoetics/node-js-event-emitter-explained-d4f7fd141a1a)
- [Event Driven Programming](https://alligator.io/nodejs/event-driven-programming/)
- [Node Event Emitter](https://www.tutorialspoint.com/nodejs/nodejs_event_emitter.htm)
- [Node Docs: Events](https://nodejs.org/api/events.html)