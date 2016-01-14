Before you get started, you'll need to get a GiantBomb API key. The key will be sent with every request you make. If you don't have an API key, you can get one from http://giantbomb.com/api.

## Usage

This package exposes single function that returns a new client object. Just pass in your API key and start fetching data!

```js
var giantbomb = require('giantbomb');
var gb = giantbomb('API_KEY_HERE');

gb.showGame(16909, function(err, res, body) {
  // Display details for Mass Effect.
});
```