## Methods

- `get(companyId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single company

```js
gb.companies.get(1, {}, (err, res, json) => {
  // Returns all information about EA Games.
  console.log(json);
});
```

#### Fetch a list of all companies

```js
gb.companies.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search companies by name

```js
gb.companies.search('double fine', {}, (err, res, json) => {
  console.log(json);
});
```