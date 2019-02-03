# Hash Tables
## Summary

Components have a life-cycle, and it is important to know it! Mounting, Updating, and Unmounting are the core concepts of the component life-cycle. Mounting is the process of the class component being constructed, recieving state from props (if applicable), react "mounting" or rendering to the DOM, and finally running any componentdidmount method that may change state or update a db, ect. Updating is the next part of the life-cycle. This occurs anytime State or Props is updated. The component will receive the updated Props, but the constructor method will NOT run. Checks are made to see if the component updated, and if it did it will be re-rendered to the DOM. The final part of the life-cycle is the unmount. This happened when a component is removed from the DOM, and right before it is removed the `componentWillUnmount` method is called. This method should be used to clean up any socket connections, or dependencies that the component may be tied to.

### Resources
- [React Basics Recap](https://medium.freecodecamp.org/these-are-the-concepts-you-should-know-in-react-js-after-you-learn-the-basics-ee1d2f4b8030)
