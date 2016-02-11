## Methods

- `get(themeId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single themes's details

```js
gb.themes.get(3, {}, (err, res, json) => {
  // Returns details for Sci-fi.
  console.log(json);
});
```

#### Fetch a paginated list of themes

```js
gb.themes.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search themes by name

```js
gb.themes.search('horror', {}, (err, res, json) => {
  console.log(json);
});
```
