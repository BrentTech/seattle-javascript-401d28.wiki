# Socket.io & Socket.io Namespaces and Rooms


## Socket.io
### Summary
Socket.io is a JavaScript library that allows for real-time bidirectional communication between clients and servers. There are two different parts to the library, the client side and the server side. They are available as via NPM and allow for event driven communication using emit()'s and on()'s. This is, of course, expanded further as you become more familiar with the library.

Socket.io is extremely widely used and supported. Finding assistance is much easier because of this. Express Servers are recommended for use with Socket.io because they make the process the easiest with defining routes and other things, however, any other node-server framework can be used.

#### Resources
- [Socket.io Tutorial](https://www.tutorialspoint.com/socket.io/)
- [Socket.io Chat App](https://socket.io/get-started/chat/)
- [Getting Started](https://socket.io/docs/)
##### Bookmark Resources
- [Socket.io Server API](https://socket.io/docs/server-api)
- [Socket.io Client API](https://socket.io/docs/client-api)
- [Client Tool](https://amritb.github.io/socketio-client-tool/)

## Socket.io Namespaces and Rooms
### Summary
Socket.io uses 'namespaces' which are similar to different route endpoints that we learned about when doing ExpressJS servers. The use of namespaces allows for connections to be separated and identified easily. You can use default namespaces, or define your own. It is important to know that the namespace is an implementation deatil of Socket.io and is unrelated to the actual URL.

Rooms are a arbitrary channels that can be defined within a namespace. These can be joined or left, and allow for more fine tuned event based communication.


#### Resources
- [Rooms and Namespaces](https://socket.io/docs/rooms-and-namespaces/)
- [Remote Connections](https://socket.io/docs/rooms-and-namespaces/#Sending-messages-from-the-outside-world)
##### Bookmark Resources
- [Socket.io Emit Cheatsheet](https://socket.io/docs/emit-cheatsheet/)