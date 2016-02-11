> **Note:** User reviews can't be meaningfully searched since the `deck` and `description` fields are not filterable.

## Methods

- `get(userReviewId, config, callback)`
- `list(config, callback)`

## Examples

#### Get a single user review by ID

```js
gb.userReviews.get(7967, {}, (err, res, json) => {
  // Returns a user review for Freelancer.
  console.log(json);
});
```

#### List all user reviews

```js
gb.userReviews.list({}, (err, res, json) => {
  console.log(json);
});
```
