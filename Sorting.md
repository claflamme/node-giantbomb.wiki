Collections of data from `list()` or `search()` methods can be sorted by any field that the API allows. To sort results, just set the `sortBy` and `sortDir` properties of a method's `config` argument:

```js
const config = {
  sortBy: 'name',
  sortDir: 'asc'
};

gb.platforms.list(config, (err, res, json) => {
  console.log(json);
});
```

The `sortDir` property can be either `'asc'` or `'desc'`, for ascending or descending order.

Keep in mind that not all fields are sortable for every resource. Double check the official API docs if you're uncertain.