A "detail method" returns the details of a single object (e.g. a game, a review, whatever). This is in contrast to list methods, which return paginated collections of objects, typically with less data per result.

The most common detail method is `get()`, which takes an object ID as an argument.

## Configuring `get()`

All `get()` methods share the same set of options, which are passed in via the `config` argument. Right now, the API only provides one configurable option for detail objects.

#### Options

- `fields` An array containing the names of fields to allow in the response.

#### Example

```js
// This example uses `gb.games.get()`, but the format is the same for
// all resource types.

const config = {
  fields: ['id', 'name', 'site_detail_url']
};

gb.games.get(16909, config, (err, res, json) => {
  // Returns the ID, name, and URL for Mass Effect.
  console.log(json);
});
```