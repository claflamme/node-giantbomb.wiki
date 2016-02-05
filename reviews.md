#### Methods

- [`reviews.get()`](#reviewsget)
- [`reviews.list()`](#reviewslist)

> **Note:** Reviews can't be meaningfully searched since the `deck` and `description` fields are not filterable.

## reviews.get()

Returns the details of a specific review.

```js
const config = {};

gb.reviews.get(250, config, (err, res, json) => {
  // Returns a review for Darksiders.
  console.log(json);
});
```

### Arguments

1. `reviewId` - The ID of the review.
2. `config` - An object to configure the results.
3. `callback(err, res, json)` - A function invoked when the request is completed.

### Config Object

- `fields` An array of fields to be returned. You can find the full list of available fields [here](http://www.giantbomb.com/api/documentation#toc-0-36).

## reviews.list()

Returns a paginated list of reviews. Results can be sorted and filtered. By default, results are sorted by `publish_date`, with newest ones first.

```js
const config = {};

gb.reviews.list(config, (err, res, json) => {
  console.log(json);
});
```

### Arguments

1. `config` - An object to configure the response.
2. `callback(err, res, json)` - A function invoked when the request is completed.

### Config Object

- `fields` An array of fields to return for each review. Default is all fields.
- `page=1` Which page of results to return.
- `perPage=10` Number of results to include per page.
- `sortBy='publish_date'` Name of the field to sort results by.
- `sortDir='desc'` Direction to sort by ('asc' or 'desc').
- `filters` An array of filters to apply to the results. See the [Filters](Filters) section for details.

##### Sortable Fields:

`dlc_name`, `game`, `publish_date`, `reviewer`, `score`.

##### Filterable Fields:

Same as sortable fields.
