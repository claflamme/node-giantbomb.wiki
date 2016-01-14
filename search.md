### search(q, config, callback)

Searches the database for a given query string. This method can be configured to search any or all valid resources, and to select which fields are returned. The default behaviour is to search all resources and return all fields.

```js
gb.search('mass effect', {}, function(err, res, body) {
  console.log(body.results);
});
```

#### Arguments

- `q` - The query string to search for.
- `config` - A plain key-value map for configuring search results.
- `callback(err, res, body)` - A callback invoked when the request is complete.

#### Config Object

The config argument can be used to further refine the search results. Possible options are shown below with their default values (if applicable):

- `limit=10` Maximum number of results to return.
- `page=1` The page of the results to display.
- `resources` An array of resource types that acts as a whitelist. Returns results of any resource type if none are specified. See below for allowed types.
- `fields` An array of field names to be returned with each result. Returns all fields if none are specified. The _resource_type_ field will always appear on search results.

#### Valid Resources

Not all resources can be searched. The following is a list of valid resource types to pass to the config object. You can use any, all, or none of them.

- game
- franchise
- character
- concept
- object
- location
- person
- company
- video

---

#### Examples

##### Search only for `game` resources, return only the id, name, and wiki URL.

```js
var config = {
  resources: ['game'],
  fields: ['id', 'name', 'site_detail_url'],
};

gb.search('mass effect', config, function(err, res, body) {
  console.log(body.results);
});
```

Output:

```js
[ { id: 16909,
    name: 'Mass Effect',
    site_detail_url: 'http://www.giantbomb.com/mass-effect/3030-16909/',
    resource_type: 'game' },
  { id: 26087,
    name: 'Mass Effect: Galaxy',
    site_detail_url: 'http://www.giantbomb.com/mass-effect-galaxy/3030-26087/',
    resource_type: 'game' }
  // truncated 8 more results...
```