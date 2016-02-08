> **Note:** Reviews can't be meaningfully searched since the `deck` and `description` fields are not filterable.

#### Methods

- [`reviews.get()`](#reviewsget)
- [`reviews.list()`](#reviewslist)

## reviews.get()

Returns the details of a specific review.

```js
const config = {};

gb.reviews.get(250, config, (err, res, json) => {
  // Returns a review for Darksiders.
  console.log(json);
});
```

#### Arguments

1. `reviewId` The ID of the review.
2. `config` An object to configure the response. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is completed.

## reviews.list()

Returns a paginated list of reviews. Results can be sorted and filtered. By default, results are sorted by `publish_date`, with newest ones first.

```js
const config = {};

gb.reviews.list(config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `config` An object to configure the response. See [this section](Configuring-Requests) for details.
2. `callback(err, res, json)` A function invoked when the request is completed.

#### Config Defaults

By default, reviews are sorted in descending order by their published date.

##### Sortable Fields:

`dlc_name`, `game`, `publish_date`, `reviewer`, `score`.

##### Filterable Fields:

Same as sortable fields.
