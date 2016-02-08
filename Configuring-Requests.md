All methods take a `config` object that can be used to paginate, sort, and filter results to your liking. You can also select which fields should be returned - for some resources, returning only the required fields can drastically speed up requests.

Even if you're not configuring a request, the argument is still required as a blank object. Consistent argument placement makes documentation easier to read and keeps code simple.

## Configuring `get()`

Every resource has a `get()` method that accepts a single object ID and returns the corresponding object. The configuration argument for `get()` methods only has one option which specifies the fields to return.

### Options

- `fields` An array of field names to include in the response.

### Example

```js
const config = {
  fields: ['id', 'name']
};

gb.games.get(16909, config, (err, res, json) => {
  console.log(json.results);
});

// Output:
// { id: 16909, name: 'Mass Effect' }

```

## Configuring `list()` and similar

Most methods in this package return multiple results. `list()` and `search()` are examples of such, and allow a fair bit of configuration.

### Options

- `fields` An array of field names to include in the response.
- `page` The page of results you want returned.
- `perPage` Number of results to include per page.
- `sortBy` The field name to sort results by.
- `sortDir` The direction in which to order the results when sorting ("asc" or "desc").
- `filters` An array of filters to apply to the results, to narrow what is returned. See the [Filters](Filters) page for more details.

Some methods have default config settings, so check a method's documentation to see how it is configured.

For example, by default, `games.list()` sorts the results by the number of user reviews, so that the most popular games are at the top of the results.

### Example

This code will output the ID and name of the 10 PC games with the highest number of user reviews:

```js
const config = {
  fields: ['id', 'name'],
  page: 1,
  perPage: 10,
  sortBy: 'number_of_user_reviews',
  sortDir: 'desc',
  filters: [
    { field: 'platforms', value: 94 }
  ]
};

gb.games.list(config, (err, res, json) => {
  console.log(json.results);
});
```

##### Output

```js
[ { id: 20457, name: 'Grand Theft Auto IV' },
  { id: 20504, name: 'Fallout 3' },
  { id: 2133, name: 'Call of Duty 4: Modern Warfare' },
  { id: 17280, name: 'BioShock' },
  { id: 20487, name: 'Borderlands' },
  { id: 23245, name: 'Batman: Arkham Asylum' },
  { id: 2950, name: 'Assassin\'s Creed' },
  { id: 16909, name: 'Mass Effect' },
  { id: 20569, name: 'Resident Evil 5' },
  { id: 24713, name: 'Modern Warfare 2' } ]
```

