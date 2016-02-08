#### Methods

- [`concepts.get()`](#conceptsget)
- [`concepts.list()`](#conceptslist)
- [`concepts.search()`](#conceptssearch)

## concepts.get()

Returns detailed information about a concept.

```js
const config = {};

gb.concepts.get(1, config, (err, res, json) => {
  // Returns details about "Double Jump"
  console.log(json);
});
```

#### Arguments

1. `conceptId` The ID of the desired concept.
2. `config` An object to configure the results. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is completed.

## concepts.list()

Returns a paginated list of concepts. Results are not sorted by default.

```js
const config = {};

gb.concepts.list(config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `config` An object to paginate, sort, and filter the results. See [this section](Configuring-Requests) for details.
2. `callback(err, res, json)` A function invoked when the request is completed.

#### Sorting & Filtering

See the [Filters](Filters) section to learn how to filter results, and the official documentation for which fields can be sorted and filtered:

http://www.giantbomb.com/api/documentation#toc-0-11

## concepts.search()

This is a convenience method that is almost identical to `concepts.list()`. The only difference is that this method takes a search query as its first argument.

```js
const config = {};

gb.games.search('jump', config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `q` A search query, used to filter concepts by name.
2. `config` An object to paginate, sort, and filter the results. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is complete.
