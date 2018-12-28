# TCP Notes
### Transmission Control Protocol

## HTTP (HyperText Transfer Protocol)
Stateless - It doesn't remember or care about anything session to session.

Analogy - Get has the full address on the outside
        - Post has minimal information on the outside, and most of the information hidden inside.


```
'use strict'

const uuid = require('uuid/v4');
const net = require('net');
const EventEmitter = require('events');

const port = process.env.PORT || 3000;
const server = net.createServer();

const socketPool = {};
const commands = {};

server.on('connection', (socket) => {
  let id = uuid();
  socketPool[id] = {
    id: id,
    nickname: `User-${id{`,
    socket: socket,
  };

  socket.on('data', (buffer) => {
    // console.log(buffer);
    // console.log(buffer.toString());
    dispatchAction(id, buffer);
  });

});

const dispatchAction = (userid, buffer) => {
  let entry = parse(buffer);
  // console.log('entry');
  if(entry && typeof commands[entry.command] === 'function') {
  commands[entry.command](entry, userid);
  }
}

const parse = (buffer) => {
  let text = buffer.toString().trim();
  if( !text.startsWith('@') {
    return null;
  };
  let [command, payload] = text.split(/\s+(.*)/);
  let [target, message] = payload.split(/\s+(.*)/);

  return {command, payload, target, message};
};

commands['@all'] = (data, userid) {
  // console.log(data);
  // console.log(userid);
  for( let connection in socketPool) {
    let user = socketPool[connection];
    user.socket.write(`<${socketPool[userid].nickname}>: ${data.payload}\n`)
  }
};

command['@nick'] = (data, userid) => {
  socketPool[userid].nickname = data.target;
}




server.listen(port, () => {
  console.log(`server listening on ${port}`)
});


```