## Methods

- `get(accessoryId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single accessory's details

```js
gb.accessories.get(95, {}, (err, res, json) => {
  // Returns details for the Steam Controller.
  console.log(json);
});
```

#### Fetch a paginated list of accessories

```js
gb.accessories.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search accessories by name

```js
gb.accessories.search('wii', {}, (err, res, json) => {
  console.log(json);
});
```
