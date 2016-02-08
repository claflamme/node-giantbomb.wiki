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

#### Arguments

- `gameId` The resource ID of the desired game.
- `config` An object to configure the response. See [this section](../Configuring-Requests) for details.
- `callback(err, res, json)` A function invoked when the request is completed.

## games.list()

Returns a paginated list of games. This is a very customizable method - results can be sorted and filtered in quite a few ways. I **highly recommend** returning only the fields that you need, since fields with relational data really slow down the results.

By default, results are sorted by `number_of_user_reviews` so the most popular games are at the top of the list. This slightly slows the results, but it's the desired functionality for almost every implementation I've seen.

```js
const config = {};

gb.games.list(config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

- `config` An object to configure the response. See [this section](../Configuring-Requests) for details.
- `callback(err, res, json)` A function invoked when the request is completed.

#### Config Defaults

By default, games are sorted in descending order by the `number_of_user_reviews` field. This functions something like a popularity index, so the most well known games show up at the top of the list.

##### Sortable Fields:

`date_added`, `date_last_updated`, `id`, `name`, `number_of_user_reviews`, `original_game_rating`, `original_release_date`

##### Filterable Fields:

`aliases`, `date_added`, `date_last_updated`, `expected_release_month`, `expected_release_quarter`, `expected_release_year`, `id`, `name`, `number_of_user_reviews`, `original_release_date`, `platforms`

## games.search()

This is a convenience method that is almost identical to `list()`. The only difference is that this method takes a search query as its first argument. 

```js
const config = {};

gb.games.search('mass effect', config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `q` A search query, used to filter by name.
- `config` An object to configure the response. See [this section](../Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is complete.
