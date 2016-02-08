#### Methods

- [`platforms.get()`](#platformsget)
- [`platforms.list()`](#platformslist)
- [`platforms.search()`](#platformssearch)

## platforms.get()

Returns detailed information about a platform. 

```js
const config = {};

gb.platforms.get(1, config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `platformId` The platform's ID.
2. `config` An object to configure the response. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is completed.

## platforms.list()

Returns a paginated list of game platforms. Results can be sorted and filtered.

Currently, results are not sorted by default. They should ideally be sorted by `install_base`, but there is [an API bug](http://www.giantbomb.com/forums/api-developers-3017/platforms-endpoint-sorting-incorrectly-by-install--1791497) when sorting by that field.

```js
const config = {};

gb.platforms.list(config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `config` An object to configure the response. See [this section](Configuring-Requests) for details.
2. `callback(err, res, json)` A function invoked when the request is completed.

##### Sortable Fields:

`abbreviation`, `date_added`, `date_last_updated`, `id`, `install_base`, `name`, `online_support`, `original_price`, `release_date`

##### Filterable Fields:

The same as Sortable fields, with the addition of `company`.

## platforms.search()

This is a convenience method that is almost identical to `list()`. The only difference is that this method takes a search query as its first argument.

```js
const config = {};

gb.platforms.search('playstation', config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `q` A search query, used to filter by name.
2. `config` An object to configure the response. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is complete.