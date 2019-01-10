# HTTP and REST
## Summary
As we know HTTP stands for HyperText Transfer Protocol. It is the stateless protocol that is used to communicate between clients and servers. It is foundational to how the internet works.

> To make this possible, it assumes very little about a particular system, and does not keep state between different message exchanges.

John talks about the bucket and the well as an analogy for HTTP requests/response. These requests use URLs (Uniform Resource Locators). HTTPS is now also available and is a secured connection. To review these are the verbs that we use with these HTTP calls in a RESTful api/application:
* GET - retrieve an existing resource.
* POST - create a new resource.
* PUT - update an existing resource.
* DELETE - delete an existing resource.

Lesser known verbs:

* HEAD - similar to GET but without a message body.
* TRACE - retrieves the hops that a request takes to/from the server.
* OPTIONS - used to retrieve the server capabilities.

**Server Codes**
* 1xx - Informational Messages
* 2xx - Successful
* 3xx - Redirection
* 4xx - Client Error
* 5xx - Server Error

#### Resources
- [HTTP Basics](https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177)
- [HTTP and REST](https://www.youtube.com/watch?v=Q-BpqyOT3a8)
##### Bookmark Resources
- [HTTP Reference](https://code-maze.com/the-http-reference/)
- [REST Reference](https://www.restapitutorial.com/lessons/httpmethods.html)