# Express

## Code Review - json-server
To extend and modify a json-server. npm  i json-server this will install it locally to the file

```
'use strict';

const jsonServer = require('json-server');
const server = jsonServer.create();
const router = jsonServer.router('./db/db.json');
const middlewares = jsonServer.defaults();

/*
{
  count: 10,
  results: [
    {},
    {},
    {}
  ]
}
*/

router.render = (req, res) => {
  res.jsonp({
    count: res.locals.data.length;
    results: res.locals.data
  });
};

server.use(middlewares);
server.use(router);
server.listen(3000, () => console.log('Server is up on 3000');
```

## Summary
### Notes from class
Express behind the scenes is an event handler system. It isn't wired exactly like that, however, it functions that way.
* Req
  * Body {} - is an object
  * Head {} - is an object
  * Params {} - is an object, /foo/:id - these are the params with the key being the id, or a replacement
  * Query {} - is an object /foo?=

```
app.get(/foo/:id/:action)
```
```
http:/ch/foo/17/nuke
```
```
req.params = {
  id: 17
  action: "nuke"
}
```
This is how this is parsed. You can change this, and in the case of req.body you can modify all of this by accessing it using different key/value pairs. You can add things onto the req, and tack things on.

Request objects have a buffer and you are able to read it with json and work with it. app.use(express.json()) is what allows that to happen. This allows a server to accept a put or posted object to you. So you can receive it, convert it into a usable object, and make it available to you.

We use express middleware for a few things. Verification of things, logging things, and change data as you go.

### Resources
- [template](https://www.google.com)