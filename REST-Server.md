# REST Server

### Summary
**Middleware**
Middleware Functions are functions that have access to the Request object, Response object, and the next middleware function in an application/servers request-response cycle. Middleware functions are used to modify these objects in a sequence. They can either be defined as a function and passed to the app.get (example) as an argument, or they can be passed to an app.use(middlewareFunction) which will run this function synchronously every request-response cycle.

It should be noted that order very much matters. The order of execution and declaration can have an impact on how your middleware executes within the request-response cycle. Middleware functions accept req, res, and next as arguments. Next is a function that can be called to signal the next middleware to begin executing.

**Express Router**
Express Router is a slimmed down Express application for use when handling routes. You can instantiate a new router as:
```
let router = express.Router();
```
Later on you will build your routes by a familiar express format of router.get or router.post. This allows you to build a more modular codebase. We are able to create and execute middleware just the same as before using router.use(). If your router middleware will be executing on a parameter or query of the route you can use router.param() or router.query().

Another way, and a shorthand, to begin calling routes in your application is the use of app.route(). When this is called it allows your to begin multiple routes. Here is a helpful code snippet from the readings:
```
// ROUTES
// ==============================================

app.route('/login')

    // show the form (GET http://localhost:8080/login)
    .get(function(req, res) {
        res.send('this is the login form');
    })

    // process the form (POST http://localhost:8080/login)
    .post(function(req, res) {
        console.log('processing');
        res.send('processing the login form!');
    });
```

##### Resources
* [Express Routing](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4)
* [Express Middleware](https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm)
* [Express Middleware Explained](https://www.youtube.com/watch?v=9HOem0amlyg)
* [Using Express Routing](https://expressjs.com/en/guide/routing.html)
* [Using Express Middleware](https://expressjs.com/en/guide/using-middleware.html)
* [Express Middleware List](https://expressjs.com/en/resources/middleware.html)