## Methods

- [`getById`](#getById)
- [`list`](#list)
- [`listById`](#listById)
- [`search`](#search)

---

### getById(gameId, config, callback)

Returns detailed information about a game. This method returns **a lot** of information so I would advise specifically requesting only the fields you need.

```js
gb.games.getById(16909, {}, (err, res, json) => {
  // Returns all fields for the game.
  console.log(json);
});
```

#### Arguments

- `gameId` - The resource ID of the desired game.
- `config` - An object to configure the response.
- `callback(err, res, json)` - A function invoked when the request is completed.

#### Config Object

- `fields` An array that whitelists which fields will be returned. You can find the full list of available fields [here](http://www.giantbomb.com/api/documentation#toc-0-14).

#### Examples

##### Returning only the name and URL for a game:

```js
const config = {
  fields: ['name', 'site_detail_url'],
};

gb.games.getById(16909, config, (err, res, json) => {
  console.log(json.results);
});
```
