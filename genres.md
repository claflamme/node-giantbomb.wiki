## Methods

- `get(genreId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single genre's details

```js
gb.genres.get(1, {}, (err, res, json) => {
  // Returns details for the "action" genre.
  console.log(json);
});
```

#### Fetch a paginated list of genres

```js
gb.genres.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search genres by name

```js
gb.genres.search('adventure', {}, (err, res, json) => {
  console.log(json);
});
```
