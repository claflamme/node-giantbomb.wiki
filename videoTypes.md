## Methods

- `get(videoTypeId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single video type's details

```js
gb.videoTypes.get(2, {}, (err, res, json) => {
  // Returns details for the "Review" video type.
  console.log(json);
});
```

#### Fetch a paginated list of video types

```js
gb.videoTypes.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search video types by name

```js
gb.videoTypes.search('review', {}, (err, res, json) => {
  console.log(json);
});
```
