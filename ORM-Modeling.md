# Async
## Summary

**Mongoose**

**Mongoose Populate Virtuals**
Populating Virtuals allows a similar relationship to what we did in SQL servers with JOINs. It associates two collections or documents together. When building out a populate virtual you will need ref:, localField:, and foreignField:. These will assciate what you are using, and how they relate to each other. This, if done static, would be a lot of processing power. So you use Mongoose Middleware Pre-/Post- to do work when you need it done, and not always.

**Mongoose Middleware** is also known as Life-Cycle Hooks. They create a relation, or can trigger, off of a Pre-  or Post-. The hook will happen before or after the triggering event. These hooks are different than we will be learning about it React.
> Middleware (also called pre and post hooks) are functions which are passed control during execution of asynchronous functions.



### Resources
- [Mongoose Subdocs](https://mongoosejs.com/docs/subdocs.html)
- [Mongoose Populate Virtuals](https://mongoosejs.com/docs/populate.html#populate-virtuals)
- [Mongoose Middleware](https://mongoosejs.com/docs/middleware.html)
