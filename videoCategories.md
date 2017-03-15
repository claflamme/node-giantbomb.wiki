## Methods

- `get(videoCategoryId, [config], callback)`
- `list([config], callback)`

## Examples

#### Get a single video category's details

```js
gb.videoCategories.get(23, (err, res, json) => {
  // Returns details for the "Giant Bombcast" category.
  console.log(json);
});
```

#### Fetch a paginated list of video categories

```js
gb.videoCategories.list((err, res, json) => {
  console.log(json);
});
```
