#### Methods

- [`getById`](#getbyid)
- [`list`](#list)
- [`listById`](#listById)
- [`search`](#search)

## getById

##### `gb.games.getById(gameId, config, callback)`

Returns detailed information about a game. This method returns **a lot** of information so I would advise specifically requesting only the fields you need.

```js
gb.games.getById(16909, {}, (err, res, json) => {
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

### Examples

##### Returning only the name and URL for a game:

```js
const config = {
  fields: ['name', 'site_detail_url'],
};

gb.games.getById(16909, config, (err, res, json) => {
  console.log(json.results);
});
```

## list

##### `gb.games.list(config, callback)`

Returns a paginated list of games. This is a very customizable method - results can be sorted and filtered in quite a few ways. I **highly recommend** returning only the fields that you need, since fields with relational data really slow down the results.

By default, results are sorted by `number_of_user_reviews` so the most popular games are at the top of the list. This slightly slows the results, but it's the desired functionality for almost every implementation I've seen.

```js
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
- `filters` An array of filters to apply to the results. See the section on [Filters](Filters) for details.

##### Sortable Fields:

`date_added`, `date_last_updated`, `id`, `name`, `number_of_user_reviews`, `original_game_rating`, `original_release_date`

##### Filterable Fields:

`aliases`, `date_added`, `date_last_updated`, `expected_release_month`, `expected_release_quarter`, `expected_release_year`, `id`, `name`, `number_of_user_reviews`, `original_release_date`, `platforms`
