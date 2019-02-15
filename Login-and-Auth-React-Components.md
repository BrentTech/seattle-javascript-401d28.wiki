# Authentication
## Summary
RBAC stands for Role-Based Access Control. It is a way to manage access by creating permission groups. It allows for access to be handled more easily to scale, and ensures that permissions can be reviewed and adjusted as needed. When bringing in this functionality to React we can use state to help determine if someone has permission to perform an action or not. There are some amazing libraries to assist with managing this via state. Cookies come to play here as it is a great way to keep track of our jsonwebtoken and verify if the user has access. You can keep these cookies around if you would like which will allow the user to remain logged in for a determined amount of time!


### Resources
- [What is RBAC?](https://digitalguardian.com/blog/what-role-based-access-control-rbac-examples-benefits-and-more)
#### Bookmarks
- [React-Cookies Component](https://www.npmjs.com/package/react-cookies)
- [React-Cookie Library](https://www.npmjs.com/package/react-cookie)