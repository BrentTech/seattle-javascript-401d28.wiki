#Socket.io Continued

Using the route and query string from api work and hijacking it for socket.io.

http://localhost:3000/**codefellows**

The bold word is the namespace. The "/" namespace for socket.io is default, and we have been on it the entire time. You can connect to any namespace so long as the server is setup for handle them. Each namespace is able to have N number of rooms. A route can have N number of namespaces.

You can connect to one room per connection to a namespace.

When you are building out socket.io emits and ons you can have one emit be received by different rooms, and they process the information differently.