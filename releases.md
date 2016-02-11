## Methods

- `get(releaseId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single releases's details

```js
gb.releases.get(74011, {}, (err, res, json) => {
  // Returns details for the US release of Mass Effect on PC.
  console.log(json);
});
```

#### Fetch a paginated list of releases

```js
gb.releases.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search releases by name

```js
gb.releases.search('mass effect', {}, (err, res, json) => {
  console.log(json);
});
```
