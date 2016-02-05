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

### Arguments

1. `companyId` - The company's ID.
2. `config` - An object to configure the results.
3. `callback(err, res, json)` - A function invoked when the request is completed.

### Config Object

- `fields` An array of fields to be returned. You can find the full list of available fields [here](http://www.giantbomb.com/api/documentation#toc-0-8).

## companies.list()

Returns a paginated list of companies. Results can be sorted and filtered. By default, results are sorted alphabetically.

```js
const config = {};

gb.companies.list(config, (err, res, json) => {
  console.log(json);
});
```

### Arguments

1. `config` - An object to configure the response.
2. `callback(err, res, json)` - A function invoked when the request is completed.

### Config Object

- `fields` An array of fields to return for each company. Default is all fields.
- `page=1` Which page of results to return.
- `perPage=10` Number of results to include per page.
- `sortBy='name'` Name of the field to sort results by.
- `sortDir='asc'` Direction to sort by ('asc' or 'desc').
- `filters` An array of filters to apply to the results. See the section on [Filters](Filters) for details.

##### Sortable Fields:

`abbreviation`, `date_added`, `date_founded`, `date_last_updated`, `id`, `location_city`, `location_country`,
`location_state`, `name`

##### Filterable Fields:

The same as sortable fields.

## companies.search()

This is a convenience method that is almost identical to `list()`. The only difference is that this method takes a search query as its first argument, which is used to filter results by name.

```js
const config = {};

gb.companies.search('double fine', config, (err, res, json) => {
  console.log(json);
});
```

### Arguments

1. `q` - A search query, used to filter by name.
2. `config` - An object to configure the response.
3. `callback(err, res, json)` - A function invoked when the request is complete.

### Config Object

All config options and their defaults are the same as the `list()` method. The sortable and filterable fields are the same as well.
