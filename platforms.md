## Methods

- `get(platformId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single platform

```js
gb.platforms.get(1, {}, (err, res, json) => {
  console.log(json);
});
```

#### Fetch a list of all platforms

```js
gb.platforms.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search platforms by name

```js
gb.platforms.search('playstation', {}, (err, res, json) => {
  console.log(json);
});
```