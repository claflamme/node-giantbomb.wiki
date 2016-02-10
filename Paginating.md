Paginating through collections of results is simple and can be done through the `config` argument for list-style methods. Just set a `page` property in the config and make the request:

```js
const config = { page: 1 };

gb.platforms.list(config, (err, res, json) => {
  // Returns the first page of platforms from the API.
  console.log(json);
});
```

To fetch a different page, change the value of `config.page` and call the method again.

You can also set the number of items to return per page, by setting the `perPage` property. By default, it is set to 10. The API has a hard limit of 100 items per page.

```js
const config = { page: 2, perPage: 10 };
```

The response data from the server will indicate how many total pages there are, as well as how many total items. You can use this information to build a paginator for your own app.

```js
const config = { page: 1, perPage: 10 };

gb.platforms.list(config, (err, res, json) => {
  console.log('There are %d pages...', json.number_of_page_results);
  console.log('...and %d total items', json.number_of_total_results);
});
```
