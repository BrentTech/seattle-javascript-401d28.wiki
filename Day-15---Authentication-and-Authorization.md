Authentication - Who you are.
Authorization - What you can do.

Auth-Server
1) create a user/account
```
app.post('/signup', () => {});
```
Need to get good info. We are going to require a Username and a Password. We will also allow an email to be entered.

Passwords - hashing
BCrypt is the current standard.
MD5 used to be, but has been cracked.

The trick is that it is one-way and repeatable.

After encryption we receive a JWT.

2) Sign-In
```
app.post('/signin', () => {});
```
It is a post as we are creating a session with a token. To validate the password in this process we will BCrypt and compare(). This is a boolean operation and will either send a token or not.

We will use a fairly stock server.js with an app.use(authRouter). This will be a similar structure to the v1 router.

We will create AUTH middleware that will allow for verification for any route after that.

index file
```
'use strict';

require('dotenv').config();
const mongoose = require('mongoose');
const option = { useNewUrlParser: true, useCreateIndex: true, };

mongoose.connect(process.env.MONGODB_URI, options);

require('./src/app.js').start(process.env.PORT);
```

.env
```
MONGODB_URI=mongodb://localhost:3000
PORT=3000
SECRET=changethisplease
```

app.js
```
'use strict';

const express = require('express');
const cors = require('cors');
const morgan = require('morgan');

const errorHandler('./middleware/500.js');
const notFoundHandler('./middleware/404.js');
const authRouter('./auth/router.js');

// create the server
const app = express();

//app level middleware
app.use(cors());
app.use(morgan('dev);
app.use(express.json());
app.use(express.urlencoded({extended:true}));

//routes
app.use(authRouter);

//catchalls
app.use(notFoundHandler);
app.use(errorHandler);

module.exports = {
  server: app,
  start: (port) => {
    app.listen(port, () => console.log(`App started on port ${port}!`;
  }
}

```

```
'use strict';

module.exports = (err, req, res, next) => {
  console.log('Server Error', err);
  let error = { error: err.message || err };  
  res.status(500).json(error);
}
```
```
'use strict';

module.exports = (req, res, next) => {
  let error = {error: 'Resource Not Found'}
  res.status(404).json(error)
}
```

auth/router.js
```
'use strict';

const express = require('express');
const User = require('./use-model.js');

const router = express.Router();

authRouter.post('signup', (req, res, next) => {
  let user = new User(req.body);
  user.save()
    .then(account => {
      let token = account.generateToken();
      res.status(200).send(token);
    })
    .catch(next);

});

authRouter.post('signin', auth, (req, res, next) => {
  res.status(200).send(req.token);
});

module.exports = authRouter;

```

user-model.js
```
'use strict';

const mongoose = require('mongoose');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');

const users = new mongoose.Schema({
  username: {type: String, required:true, unique:true},
  password: (type: String, required:true},
  email: {type: String},
  role: {type: String, default:'user', enum: ['admin', 'editor', 'user'] },
});

users.pre('save', function(next) {
  bcrypt.has(this.password, 10)
    .then(hashedPassword => {
      this.password = hashedPassword;
      next();
    })
    .catch(console.error);
});

users.methods.generateToken = function() {
  let token = {
    id: this._id,
    role: this.role,
  };
  return jwt.sign(token, process.env.SECRET || 'foo');
};

user.static.authenticateBasic = function(auth) {
  let query = {username: auth.username};
  return this.findOne(query)
    .then( user => user && user.comparePassword(auth.password) )
    .catch( console.error );
};

user.methods.comparePassword = function(password) {
  return bcrypt.compare( password, this.password );
    .then( valid => valid ? this : null);
}

module.exports = mongoose.model('users', users);

```
auth middleware
```
'use strict';

const User = require('./user-model.js');

module.exports = (req, res, next) => {

  try{
    let [authType, authString] = req.headers.authorization.split(/\s+/);
    switch( authType.toLowerCase() ) {
      case: 'basic':
        return _authBasic(authString);
      default:
        return _authError();
  }
  catch(e) {
    console.log(e);
  }
  
  function _authBasic(str) {
    let base64Buffer = Buffer.from(str, 'base64');
    let bufferString = base64Buffer.toString();
    let[username, password] = bufferString.split(':');
    let auth = {username, password};

    return User.authenicateBasic(auth) {
      .then( user => _authenticate(user) );
    }
  }

  function _authenticate(user) {
    if(user) {
      req.user = user;
      req.token = user.generateToken();
      next();
    }
    else {
    _authError()
    }
  }

  function _authError() {
    next('Invalid User ID/Password');
  }

});

```