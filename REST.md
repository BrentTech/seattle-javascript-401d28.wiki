# REST Representational State Transfer

* HTTP
  * Get (browser can do) | READ
  * Post (browser can do) | CREATE
  * Put - replaces | UPDATE
  * Patch - updates | UPDATE
  * Delete - aka Destroy | DELETE
    * Delete is a reserved word...all over the place. So we use the term Destroy. However, the actual protocol does a Delete.

Post in REST refers to creating a resource, however, Post in browser refers to the way we are sending data semi-securely. Remember that directly from browser to server you can only Get or Post.

API's are the way we implement more functionality. It is something you 'place' in front of a database.

JSON-server to fire up and create an API

```
{
  "posts": [
  {
    "id": 1,
    "title": "REACT Rocks",
    "author": "John"
  }
  ]
}

json-server --watch db.json

In terminal the | allows for whatever is on the left side to be given to the right side.

Documentation wise for API Swagger is THE WAY to do it.

For lab there is a stretch goal, but it is rather important. Write a little express server that can talk.
```
'use strict';

const superagent = require('superagent');
const express = require('express');
const app = express();

const API = 'http://localhost:3000'

app.set('view engine', ejs);

app.get('/', homePage);

function homePage(req, res) {

  superagent.get(`${API}/posts')
    .then( data => {
      res.render('page', {page:'list', title,'Posts', items:data.body});
    });
};

app.listen(8080, () => console.log('hello from 8080')


```

page.ejs
```
<!DOCTYPE html>

<html>
<head>
<title> <%= title %> </title>
</head>

<main>
<%- %>
</main>



```

list.ejs
```
<h2><&= title &></h2>

<section class="deck">

<% items.forEach( (item) => { %>

<header>
```
