## Methods

- `get(videoId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single video's details

```js
gb.videos.get(10974, {}, (err, res, json) => {
  // Returns a "What It Is" for Firewatch.
  console.log(json);
});
```

#### Fetch a paginated list of videos

```js
gb.videos.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search videos by name

```js
gb.videos.search('kerbal', {}, (err, res, json) => {
  console.log(json);
});
```
