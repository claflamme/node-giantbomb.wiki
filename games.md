### games(config, callback)

Returns a paginated list of games. This is a pretty customizable method so check out the details of the `config` argument below.

By default, it returns games sorted by the number of user reviews in descending order (i.e. most popular).

```js
const config = {
  fields: ['name'],
};

gb.games(config, (err, res, body) => {
  // Returns the names of the 10 most reviewed games.
  console.log(body.results);
});
```

---

#### Arguments

- `config` - An object containing refinement options for the results (see below).
- `callback(err, res, body)` - A function invoked when the request is complete.

---

#### Config Object

The following is a list of possible keys for the `config` object and their default values where applicable.

- **`perPage`**:`10` The number of results to return per page.
- **`page`**:`1` Page to return results for.
- **`fields`** Array of fields to return for each result (e.g. name, id).
- **`sortBy`**:`'number_of_user_reviews'` Name of a field to sort results by.
- **`sortDir`**:`desc` The direction by which to sort the given field. Either 'asc' or 'desc'.
- **`filters`**: An array of filter objects that refine results.
