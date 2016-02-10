#### Methods

- `get(characterId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

#### Examples

- [Get a single character](#get-a-single-character)
- [List all characters](#list-all-characters)
- [Search characters by name](#search-characters-by-name)

## Get a single character

```js
gb.characters.get(5, {}, (err, res, json) => {
  // Returns details about Zelda.
  console.log(json.results);
});
```

## List all characters

```js
gb.characters.list({}, (err, res, json) => {
  console.log(json.results);
});
```

## Search characters by name

```js
gb.games.search('zelda', {}, (err, res, json) => {
  console.log(json);
});
```