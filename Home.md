**These docs are not an authoritative reference for the Giant Bomb API.** The definitive API docs are [available here](http://www.giantbomb.com/api/documentation). That said, any known quirks or bugs in the API are listed here for the sake of developer happiness.

Make sure you look at [the README](https://github.com/claflamme/node-giantbomb/blob/master/README.md) for installation instructions.

## Overview

#### Getting Started

Once you've installed the package, just require it into a module. The package exports a factory function that creates a new API client:

```js
const giantbomb = require('giantbomb');
const gb = giantbomb('YOUR_API_KEY');
```

The `gb` constant will then contain all of the available resources, so you can do things like `gb.games.get(...)`. If you don't have an API key, you can get one from Giant Bomb [here](http://giantbomb.com/api/).

#### Fetching Data

This package provides a `get()` and `list()` method for every supported resource, with `search()` methods where applicable. Methods that fetch a collection of results can be [paginated](Paginating), sorted, and [filtered](Filters) when the API allows.

Take a look at the list of resources in the sidebar for some examples.

#### Configuration

All methods accept a `config` argument that customizes the results. See the [Configuring Results](Configuring-Results) section for more info.

#### Callbacks

The final argument for each method is a callback function. Once the request is completed, the function is called with 3 arguments, `(err, res, json)`.

- `err` Contains a throwable error object if there was an unexpected problem with the request. A "problem" means the actual HTTP request failed, not that there were no results found or something. If everything is fine, it will be set to `null`.
- `res` Contains the HTTP response object. This contains things like the HTTP status code, the hostname and path, and other details about the response from the server.
- `json` The JSON results returned from the server, as a JS object. You can actually get this from `res.body`, but the [request](https://github.com/request/request) library returns it as a convenience if you want to name it something more descriptive.
