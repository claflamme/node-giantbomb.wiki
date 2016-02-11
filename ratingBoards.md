## Methods

- `get(ratingBoardId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single rating board's details

```js
gb.ratingBoards.get(1, {}, (err, res, json) => {
  // Returns details for the ESRB.
  console.log(json);
});
```

#### Fetch a paginated list of rating boards

```js
gb.ratingBoards.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search rating boards by name

```js
gb.ratingBoards.search('esrb', {}, (err, res, json) => {
  console.log(json);
});
```
