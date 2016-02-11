## Methods

- `get(objectId, config, callback)`
- `list(config, callback)`
- `search(query, config, callback)`

## Examples

#### Get a single object's details

```js
gb.objects.get(6267, {}, (err, res, json) => {
  // Returns details for the Vault 111 Jumpsuit.
  console.log(json);
});
```

#### Fetch a paginated list of objects

```js
gb.objects.list({}, (err, res, json) => {
  console.log(json);
});
```

#### Search objects by name

```js
gb.objects.search('hammer', {}, (err, res, json) => {
  console.log(json);
});
```
