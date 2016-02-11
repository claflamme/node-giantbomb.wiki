This resource represents the various licensing regions for games around the world. There are only four: The US, the UK, Australia, and Japan.

## Methods

- `get(regionId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single regions's details

```js
gb.regions.get(1, {}, (err, res, json) => {
  // Returns details for the US region.
  console.log(json);
});
```

#### Fetch a list of regions

```js
gb.regions.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search regions by name

```js
gb.regions.search('australia', {}, (err, res, json) => {
  console.log(json);
});
```
