## Methods

- `get(conceptId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single concept's details

```js
gb.concepts.get(1, {}, (err, res, json) => {
  // Returns details for the concept of "double jump".
  console.log(json);
});
```

#### Fetch a paginated list of concepts

```js
gb.concepts.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search concepts by name

```js
gb.concepts.search('jump', {}, (err, res, json) => {
  // Returns concepts with 'jump' in the name.
  console.log(json.results);
});
```
