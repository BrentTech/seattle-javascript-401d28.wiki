# Day 8

### Resource
www.geeksforgeeks.org
www.codewars.com (keep focused on solving the problem, not making a better solution than others)
www.visualgo.net/en (not the most stable site)

## Networking and Socket.io
TCP is Statefull, because the connection is stable.
HTTP is Stateless, but uses TCP.

Web Sockets - uses both!
It is technically Stateless, however, it keeps a connection open using TCP.
Socket.io is a library that implements this process. It will feel like event driven programming.

#### Servers / Clients
Anything that can throw information is a server, anything that requests is a client.

### Socket.io server
```npm i socket.io socket.io-client```

```
//server.js
'use-strict';

const io = require('socket.io')(3000);

io.on('connection', (socket) => {
  console.log('new connection', socket.id);
  socket.on('speak', => {
    console.log({payload});
    socket.broadcast.emit('message', payload);
    //broadcast emits to all connections, but the source connection
  });
});
```

```
//logger.js
'use strict';

const io = require('socket.io-client');
const socket = io.connection('http://localhost:3000');

socket.on('message', (payload) => {
  console.log('heard', payload);
});
```

```
//app.js
'use strict';

const io = require('socket.io-client');
const socket = io.connect('http://localhost:3000');
const faker = require('faker');

setInterval( () => {
  socket.emit('speak', faker.hacker.phrase());
}, 750);
```