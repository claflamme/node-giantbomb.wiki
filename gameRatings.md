Game ratings are the individual content ratings that are displayed on the boxes of retail games. For example, the North American ESRB's ratings of E, T, and M, or the European PEGI's ratings of 12+, 16+ or 18+.

## Methods

- `get(gameRatingId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single game rating's details

```js
gb.gameRatings.get(1, {}, (err, res, json) => {
  console.log(json);
});
```

#### Fetch a paginated list of game ratings

```js
gb.gameRatings.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search game ratings by name

```js
gb.gameRatings.search('esrb', {}, (err, res, json) => {
  console.log(json.results);
});
```
