#### Methods

- [`games.get()`](#gamesget)
- [`games.list()`](#gameslist)
- [`games.search()`](#gamessearch)

## games.get()

Returns detailed information about a game. This method returns **a lot** of information so I would advise specifically requesting only the fields you need.

```js
const config = {};

gb.games.get(16909, config, (err, res, json) => {
  // Returns all fields for the game.
  console.log(json);
});
```

### Arguments

- `gameId` - The resource ID of the desired game.
- `config` - An object to configure the response.
- `callback(err, res, json)` - A function invoked when the request is completed.

### Config Object

- `fields` An array that whitelists which fields will be returned. You can find the full list of available fields [here](http://www.giantbomb.com/api/documentation#toc-0-14).

## games.list()

Returns a paginated list of games. This is a very customizable method - results can be sorted and filtered in quite a few ways. I **highly recommend** returning only the fields that you need, since fields with relational data really slow down the results.

By default, results are sorted by `number_of_user_reviews` so the most popular games are at the top of the list. This slightly slows the results, but it's the desired functionality for almost every implementation I've seen.

```js
const config = {};

gb.games.list(config, (err, res, json) => {
  console.log(json);
});
```

### Arguments

- `config` - An object to configure the response.
- `callback(err, res, json)` - A function invoked when the request is completed.

### Config Object

- `fields` An array of fields to return for each game. Default is all fields.
- `page=1` Number of the page of results to return.
- `perPage=10` Number of results to include per page.
- `sortBy='number_of_user_reviews'` Name of the field to sort results by.
- `sortDir='desc'` Direction to sort by ('asc' or 'desc').
- `filters` An array of filters to apply to the results. See the [Filters](Filters) page for details.

##### Sortable Fields:

`date_added`, `date_last_updated`, `id`, `name`, `number_of_user_reviews`, `original_game_rating`, `original_release_date`

##### Filterable Fields:

`aliases`, `date_added`, `date_last_updated`, `expected_release_month`, `expected_release_quarter`, `expected_release_year`, `id`, `name`, `number_of_user_reviews`, `original_release_date`, `platforms`

## games.search()

This is a convenience method that is almost identical to `list()`. The only difference is that this method takes a search query as its first argument.

The query string is then used to filter the `name` field, acting as a search for games by title. You could accomplish the same thing using a filter with `list`, but this is a bit more readable.

```js
const config = {};

gb.games.search('mass effect', config, (err, res, json) => {
  console.log(json);
});
```

### Arguments

1. `q` - A search query, used to filter by name.
2. `config` - An object to configure the response.
3. `callback(err, res, json)` - A function invoked when the request is complete.

### Config Object

All config options and their defaults are the same as the `list()` method. The sortable and filterable fields are the same as well.
