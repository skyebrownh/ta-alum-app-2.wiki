# Difference between express app and router

`const app = express();`

Used as express main app.

```javascript
var express = require('express'),
    dogs    = require('./routes/dogs'),
    cats    = require('./routes/cats'),
    birds   = require('./routes/birds');

var app = express();

app.use('/dogs',  dogs);
app.use('/cats',  cats);
app.use('/birds', birds);

app.listen(3000);
```

`const router = express.Router()`

Used as an express mini-app for more a modular routing structure.

```javascript
var express = require('express');

var router = express.Router();

router.get('/', function(req, res) {
    res.send('GET handler for /dogs route.');
});

router.post('/', function(req, res) {
    res.send('POST handler for /dogs route.');
});

module.exports = router;
```

`express.Router` makes it easy to separate all individual routes from cluttering the main file for the app.

[full stack overflow article](https://stackoverflow.com/questions/28305120/differences-between-express-router-and-app-get)