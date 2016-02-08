#### Methods

- [`companies.get()`](#companiesget)
- [`companies.list()`](#companieslist)
- [`companies.search()`](#companiessearch)

## companies.get()

Returns detailed information about a company. This method can return **a lot** of information so request only the fields you need.

Including relational data like characters or people tied to the company can drastically slow down results.

```js
const config = {};

gb.companies.get(1, config, (err, res, json) => {
  // Returns all information about EA Games.
  console.log(json);
});
```

#### Arguments

1. `companyId` The company's ID.
2. `config` An object to configure the results. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is completed.

## companies.list()

Returns a paginated list of companies. Results can be sorted and filtered. By default, results are sorted alphabetically.

```js
const config = {};

gb.companies.list(config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `config` An object to paginate, sort, and filter the results. See [this section](Configuring-Requests) for details.
2. `callback(err, res, json)` A function invoked when the request is completed.

#### Sorting & Filtering

See the [Filters](Filters) section to learn how to filter results, and the official documentation for which fields can be sorted and filtered:

http://www.giantbomb.com/api/documentation#toc-0-9

## companies.search()

This is a convenience method that is almost identical to `companies.list()`. The only difference is that this method takes a search query as its first argument, which is used to filter results by name.

```js
const config = {};

gb.companies.search('double fine', config, (err, res, json) => {
  console.log(json);
});
```

#### Arguments

1. `q` A search query, used to filter by name.
2. `config` An object to paginate, sort, and filter the results. See [this section](Configuring-Requests) for details.
3. `callback(err, res, json)` A function invoked when the request is complete.