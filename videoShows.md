## Methods

- `get(videoShowId, [config], callback)`
- `list([config], callback)`

## Examples

#### Get a single video show's details

```js
gb.videoShows.get(3, (err, res, json) => {
  // Returns details for the "Quick Looks" show.
  console.log(json);
});
```

#### Fetch a paginated list of video shows

```js
gb.videoShows.list((err, res, json) => {
  console.log(json);
});
```
