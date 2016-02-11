## Methods

- `get(locationId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single locations's details

```js
gb.locations.get(65, {}, (err, res, json) => {
  // Returns details for Earth.
  console.log(json);
});
```

#### Fetch a paginated list of locations

```js
gb.locations.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search locations by name

```js
gb.locations.search('the moon', {}, (err, res, json) => {
  console.log(json);
});
```
