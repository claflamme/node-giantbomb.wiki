**These docs are not an authoritative reference for the Giant Bomb API.** The definitive API docs are [available on Giant Bomb](http://www.giantbomb.com/api/documentation). That said, any known quirks or bugs in the API are listed here for the sake of developer happiness.

If you find any bugs, have any problems, or want to ask anything at all, feel free to [create an issue](https://github.com/claflamme/node-giantbomb/issues) or message [hogonalog](http://www.giantbomb.com/profile/hogonalog/) on Giant Bomb.

## Getting Started

This package exposes a single function that returns a new client object. Just pass in your API key and start fetching data!

```js
const giantbomb = require('giantbomb');
const gb = giantbomb('API_KEY_HERE');

gb.showGame(16909, (err, res, body) => {
  // Display details for Mass Effect.
});
```

If you don't have an API key, you can get one at http://giantbomb.com/api.

## Conventions

#### Method Names
Methods on the `gb` object are named after their corresponding endpoints. For example, the `gb.game()` method fetches data from the API's `/game` endpoint.

#### Config
Most methods accept a `config` argument that customizes the results. If this argument is allowed, it *must* be specified, even if it's empty. The rationale is that it's easier to understand at a glance: `{}` is obviously an empty config object, whereas `null` could be anything.

#### Callbacks
Every method that fetches data takes a function as its final argument. Once the request is completed, the function is called with 3 arguments, `(err, res, body)`.

- `err` Contains a throwable error object if there was an unexpected problem with the request. A "problem" means the actual HTTP request failed, not that there were no results found or something. If everything is fine, it will be set to `null`.
- `res` Contains the HTTP response object. This contains things like the HTTP status code, the hostname and path, and other details about the response from the server.
- `body` The HTTP response body i.e. the actual JSON returned from the server, as a JS object. You can actually get this from `res.body`, but the [request](https://github.com/request/request) library returns it as a convenience in case you want to name it something more descriptive.
