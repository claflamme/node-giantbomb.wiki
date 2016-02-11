## Methods

- `get(personId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single person's details

```js
gb.people.get(2860, {}, (err, res, json) => {
  // Returns details for Tim Schafer.
  console.log(json);
});
```

#### Fetch a paginated list of people

```js
gb.people.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search people by name

```js
gb.people.search('will wright', {}, (err, res, json) => {
  console.log(json);
});
```
