> **Note:** Reviews can't be meaningfully searched since the `deck` and `description` fields are not filterable.

## Methods

- `get(reviewId, config, callback)`
- `list(config, callback)`

## Examples

#### Get a single review by ID

```js
gb.reviews.get(250, {}, (err, res, json) => {
  // Returns a review for Darksiders.
  console.log(json);
});
```

#### List all reviews

```js
gb.reviews.list({}, (err, res, json) => {
  console.log(json);
});
```