## Methods

- `get(dlcId, [config], callback)`
- `list([config], callback)`
- `search(query, [config], callback)`

## Examples

#### Get a single DLC release

```js
gb.dlc.get(1, (err, res, json) => {
  console.log(json);
});
```

#### Fetch a list of all DLC

```js
gb.dlc.list((err, res, json) => {
  console.log(json);
});
```

#### Search DLC by name

```js
gb.dlc.search('mothership', (err, res, json) => {
  console.log(json);
});
```
