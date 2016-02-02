**These docs are not an authoritative reference for the Giant Bomb API.** The definitive API docs are [available on Giant Bomb](http://www.giantbomb.com/api/documentation). That said, any known quirks or bugs in the API are listed here for the sake of developer happiness.

## Getting Started

Installation is simple as can be:

```
npm install giantbomb
```

This package exposes a single function that returns a new client object. Just pass in your API key and start fetching data!

```js
const giantbomb = require('giantbomb');
const gb = giantbomb('API_KEY_HERE');

gb.games.getById(16909, (err, res, json) => {
  // Display details for Mass Effect.
  console.log(body.results);
});
```

If you don't have an API key, you can get one at http://giantbomb.com/api.

## Conventions

#### Config
Most methods accept a `config` argument that customizes the results. If this argument is allowed, it *must* be specified - even if it's empty. At a glance, `{}` is obviously an empty config object, whereas `null` could be anything.

#### Callbacks
Every method that fetches data takes a function as its final argument. Once the request is completed, the function is called with 3 arguments, `(err, res, json)`.

- `err` Contains a throwable error object if there was an unexpected problem with the request. A "problem" means the actual HTTP request failed, not that there were no results found or something. If everything is fine, it will be set to `null`.
- `res` Contains the HTTP response object. This contains things like the HTTP status code, the hostname and path, and other details about the response from the server.
- `json` The HTTP response body i.e. the actual JSON returned from the server, as a JS object. You can actually get this from `res.body`, but the [request](https://github.com/request/request) library returns it as a convenience if you want to name it something more descriptive.
