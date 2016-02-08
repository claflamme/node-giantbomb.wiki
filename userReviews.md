#### Methods

- [`userReviews.get()`](#userReviewsget)
- [`userReviews.list()`](#userReviewslist)

> **Note:** User reviews can't be meaningfully searched since the `deck` and `description` fields are not filterable.

## userReviews.get()

Returns the details of a specific user review.

```js
const config = {};

gb.userReviews.get(7967, config, (err, res, json) => {
  // Returns a user review for Freelancer.
  console.log(json);
});
```

#### Arguments

1. `userReviewId` The ID of the user review.
2. `config` An object to configure the response. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is completed.

## userReviews.list()

Returns a paginated list of user reviews. Results can be sorted and filtered. By default, results are sorted by `date_added`, with newest ones first.

```js
const config = {};

gb.userReviews.list(config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `config` An object to configure the response. See [this section](Configuring-Requests) for details.
2. `callback(err, res, json)` A function invoked when the request is completed.

##### Sortable Fields:

`date_added`, `date_last_updated`, `reviewer`, `score`.

##### Filterable Fields:

Same as sortable fields, with the addition of `game`.
