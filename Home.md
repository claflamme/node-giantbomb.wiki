## About these docs

These docs should not be considered an authoritative source on the GiantBomb API. They are meant to serve as a simplified, supplemental reference that is easier to browse and more welcoming to novice or beginner programmers.

If you're an intermediate or professional programmer, the raw HTTP API docs are available at http://www.giantbomb.com/api/documentation.

## Usage

Before you get started, you'll need to get a GiantBomb API key. The key will be sent with every request you make. If you don't have an API key, you can get one from http://giantbomb.com/api.

This package exposes a single factory function that returns a new client object. Just pass in your API key and start fetching data!

```js
var giantbomb = require('giantbomb');
var gb = giantbomb('API_KEY_HERE');

gb.showGame(16909, function(err, res, body) {
  // Display details for Mass Effect.
});
```

