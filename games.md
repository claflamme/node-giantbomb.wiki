#### Methods

- `get(gameId, config, callback);`
- `list(config, callback);`
- `search(query, config, callback);`

#### Examples

- [Get a single game](#get-a-single-game)
- [List all games](#list-all-games)
- [Search games by name](#search-games-by-name)
- [List games by platform](#list-games-by-platform)

## Get a single game

```js
gb.games.get(16909, {}, (err, res, json) => {
  // Returns all details for Mass Effect.
  console.log(json);
});
```

## List all games

```js
gb.games.list({}, (err, res, json) => {
  console.log(json);
});
```

## Search games by name

```js
gb.games.search('mass effect', {}, (err, res, json) => {
  console.log(json);
});
```

## List games by platform

To list by multiple platforms, you can set `value` to an array of IDs, instead.

```js
// 159 is the ID of the Apple TV platform.
const config = {
  filters: [
    { field: 'platforms', value: 159 }
  ]
};

gb.games.list(config, (err, res, json) => {
  console.log(json.results);
});
```