## Design Challenges
These should be time boxed at 1 hour.

## Warm-Ups
These should be time boxed at 1 hour, and will eventually be down to 15-30 minutes.

# Event Driven Programming
### Examples from 201 and 301
```
document.getElementById('foo').addEventListener('click', function(e) {

});

$('span').on('click', function(e) {

});

app.get('/content', (req, res) => {

});
```
E.D.D. results in a lot of code that is dormant until it is called on and is very verbose. Many would call it 'messy' code. Breaking these events down to make it more readable would be helpful, such as naming the functions and declaring them elsewhere.

There are many different approaches to modularization. In regards to EDD it is important to separate the functions from events (making them not inline callbacks) because it allows them to be testable.

To double-back on EDD. Event Driven means that you are coding something that you know will not be executed until it is triggered.


Here is the basics of event firing.
```
const EE = require('events');

const events = new EE();

console.log('in the app');

events.on('wake-up, wakeMeUp);
events.emit(wake-up, {time:'6am'});

function wakeMeUp(payload) {
  console.log('I am awake');
  console.log({payload});
}
```

### Let's look at modularizing it.
```
// logger.js
'use strict';
const events = require('./events.js');

events.on('saved', log);

function log(payload) {
  let time = new Date();
  console.log({time, payload});
}
```
```
//app.js
'use strict';

const events = require('./events.js');

const logger = require('./logger.js');
const cache = require('./cache.js');

events.emit('saved', {id:77});
```
```
//events.js
'use strict';

```
```
//cache.js
'use strict';

const events = require('./events.js');

events.on('saved', handleSave);

function handleSave(payload) {
  console.log(`Record ${payload.id} was saved.`;
{
```

EDD = Event Drive Development
  "Style" or "Pattern"
  Issues = If an event isn't heard, what do we do?
    - Maybe you require that they get heard?

TDD = Test Driven Development "A process of testing"
  "Unit Testing" - Does this function always work the way I expect?
  "Integration Testing" - Does my module work with other modules?
  "Acceptance Testing" - Does the app work as intended?

BDD = Behavior Driven Development "A style of testing"

ATDD = Acceptance Test Driven Development "A style of testing"