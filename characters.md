#### Methods

- [`characters.get()`](#charactersget)
- [`characters.list()`](#characterslist)
- [`characters.search()`](#characterssearch)

## characters.get()

Returns detailed information about a character.

```js
const config = {};

gb.characters.get(5, config, (err, res, json) => {
  // Returns details about Zelda.
  console.log(json.results);
});
```

#### Arguments

1. `characterId` The object ID of the desired character.
2. `config` An object to configure the results. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is completed.

## characters.list()

Returns a paginated list of characters. There is no default sort order for this method.

```js
const config = {};

gb.characters.list(config, (err, res, json) => {
  console.log(json.results);
});
```

#### Arguments

1. `config` An object to paginate, sort, and filter the results. See [this section](Configuring-Requests) for details.
2. `callback(err, res, json)` A function invoked when the request is completed.

#### Sorting & Filtering

See the [Filters](Filters) section to learn how to filter results, and the official documentation for which fields can be sorted and filtered:

http://www.giantbomb.com/api/documentation#toc-0-5

## characters.search()

This is a convenience method that is almost identical to `characters.list()`. The only difference is that this method takes a search query as its first argument. 

```js
const config = {};

gb.games.search('mass effect', config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `q` A search query, used to filter by name.
2. `config` An object to paginate, sort, and filter the results. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is complete.
