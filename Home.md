**These docs are not an authoritative reference for the Giant Bomb API.** They only apply to this library. That said, any known quirks or bugs in the API are included for the sake of developer happiness.

If you find any bugs, have any problems, or want to ask anything at all, feel free to [create an issue](https://github.com/claflamme/node-giantbomb/issues) or message [hogonalog](http://www.giantbomb.com/profile/hogonalog/) on Giant Bomb.

The raw API docs are available from Giant Bomb at http://www.giantbomb.com/api/documentation.

## Getting Started

Before you begin, you'll need to get a Giant Bomb API key. The key will be sent with every request you make. If you don't have an API key, you can get one from http://giantbomb.com/api.

This package exposes a single function that returns a new client object. Just pass in your API key and start fetching data!

```js
var giantbomb = require('giantbomb');
var gb = giantbomb('API_KEY_HERE');

gb.showGame(16909, function(err, res, body) {
  // Display details for Mass Effect.
});
```

## Conventions

#### Method Names
Methods on the `gb` object are named after their corresponding endpoints. For example, the `gb.game()` method fetches data from the API's `/game` endpoint.

#### Config
Most methods accept a `config` argument that customizes the results. If this argument is allowed, it *must* be specified, even if it's empty. The rationale is that `{}` is obviously a config object at first glance, whereas `null` could be anything (plus memory is cheap, so let's live it up).

#### Callbacks
Every method that fetches data takes a function as its final argument. Once the request is completed, the function is called with 3 arguments, `(err, res, body)`.

- `err` Contains a throwable error object if there was an unexpected problem with the request. A "problem" means the actual HTTP request failed, not that there were no results found or something. If everything is fine, it will be set to `null`.
- `res` Contains the HTTP response object. This contains things like the HTTP status code, the hostname and path, and other details about the response from the server.
- `body` The HTTP response body i.e. the actual JSON returned from the server, as a JS object. You can actually get this from `res.body`, but the [request](https://github.com/request/request) library returns it as a convenience in case you want to name it something more descriptive.
