This package exposes a single factory function that returns a new client object. Just pass in your API key and start fetching data!

```js
var giantbomb = require('giantbomb');
var gb = giantbomb('API_KEY_HERE');

gb.showGame(16909, function(err, res, body) {
  // Display details for Mass Effect.
});
```

If you don't have an API key, you can get one from http://giantbomb.com/api.
