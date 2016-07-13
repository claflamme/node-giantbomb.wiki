- [Basic Filters](#basic-filters)
- [Filtering By IDs](#filtering-by-ids)
- [Joined Data](#joined-data)
- [Date Filters](#date-filters)
- [Multiple Filters](#multiple-filters)

Many resources that return a **list** of results can be filtered to refine the data. For example, you can get a list of games where the title contains _"assassin"_, or retrieve specific groups of games by including their IDs.

This section uses games for examples because they support all filter types. Not all fields can be filtered, and not all resources have the same fields. Be sure to check the [official API docs](http://www.giantbomb.com/api/documentation) when in doubt.

You can specify filters in the `config` argument for methods that accept it.

## Basic Filters

The simplest filter the API provides is for a field having a certain value:

```js
const config = {
  filters: [
    { field: 'name', value: 'mass effect' }
  ]
};

gb.games.list(config, (err, res, body) => {
  // All the Mass Effect games
  console.log(body.results);
});
```

## Filtering by IDs

If you want to return a list containing only specific items, you can pass in an array of resource IDs. This is good for displaying collections and groups.

```js
const config = {
  filters: [
    { field: 'id', value: [16909, 21590] }
  ]
};

gb.games.list(config, (err, res, body) => {
  // Two results - Mass Effect 1 and 2.
  console.log(body.results);
});
```

## Joined Data
You can also filter on the IDs of joined data. When specifying multiple IDs in this way, the API **always** uses OR logic, not AND:

```js
const config = {
  filters: [
    { field: 'platform', value: [96, 121] }
  ]
};

gb.games.list(config, (err, res, body) => {
  // A list of games released on the iPhone or iPad.
  console.log(body.results);
});
```

## Date Filters

Many resources also let you specify a date range. For example, to only show games added between now and June of 2015.

Just create a filter with `field` set to the name of the date field, and a `start` and `end` property instead of `value`:

```js
const config = {
  filters: [
    {
      field: 'date_added',
      start: new Date('2015-06-01'),
      end: new Date()
    }
  ]
};

gb.games.list(config, (err, res, body) => {
  // Games added since June 2015.
  console.log(body);
});
```

The `start` and `end` properties must be Date objects or implement a [`toISOString()`](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString) method, which is the format accepted by the API.

## Multiple Filters

The `filters` property is an array, so you can include as many filter objects as you like. So long as they're considered valid by the API, you can go nuts.

For example, you can fetch all Mass Effect games released for iPhones or iPads:

```js
const config = {
  filters: [
    { field: 'name', value: 'mass effect' },
    { field: 'platforms', value: [96, 121] }
  ]
};

gb.games.list(config, (err, res, body) => {
  body.results.forEach((result) => {
    // Mass Effect: Galaxy
    // Mass Effect Datapad
    // Mass Effect: Infiltrator
    console.log(result.name);
  });
});
```

Again, keep in mind that when specifying multiple IDs in filters, the API **always** uses OR logic, not AND.