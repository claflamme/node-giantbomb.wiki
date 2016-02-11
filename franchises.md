## Methods

- `get(franchiseId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single franchise's details

```js
gb.franchises.get(1, {}, (err, res, json) => {
  // Returns all details for the Mario franchise.
  console.log(json);
});
```

#### Fetch a paginated list of franchises

```js
gb.franchises.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search franchises by name

```js
gb.franchises.search('mario', {}, (err, res, json) => {
  // Returns franchises with 'mario' in the name.
  console.log(json.results);
});
```
