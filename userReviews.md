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

### Arguments

1. `userReviewId` - The ID of the user review.
2. `config` - An object to configure the results.
3. `callback(err, res, json)` - A function invoked when the request is completed.

### Config Object

- `fields` An array of fields to be returned. You can find the full list of available fields [here](http://www.giantbomb.com/api/documentation#toc-0-42).

## userReviews.list()

Returns a paginated list of user reviews. Results can be sorted and filtered. By default, results are sorted by `date_added`, with newest ones first.

```js
const config = {};

gb.userReviews.list(config, (err, res, json) => {
  console.log(json);
});
```

### Arguments

1. `config` - An object to configure the response.
2. `callback(err, res, json)` - A function invoked when the request is completed.

### Config Object

- `fields` An array of fields to return for each user review. Default is all fields.
- `page=1` Which page of results to return.
- `perPage=10` Number of results to include per page.
- `sortBy='date_added'` Name of the field to sort results by.
- `sortDir='desc'` Direction to sort by ('asc' or 'desc').
- `filters` An array of filters to apply to the results. See the [Filters](Filters) section for details.

##### Sortable Fields:

`date_added`, `date_last_updated`, `reviewer`, `score`.

##### Filterable Fields:

Same as sortable fields, with the addition of `game`.
