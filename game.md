### game(gameId, config, callback)

Returns detailed information about a game. This method returns **a lot** of information so I would advise you to specifically request only the fields you need.

```js
gb.game(16909, {}, function(err, res, body) {
  // Returns all fields for the game.
  console.log(body.results);
});
```

---

#### Arguments

- `gameId` - The resource ID of the desired game.
- `config` - An object refining the results that are returned.
- `callback(err, res, body)` - A callback function invoked when the request is complete.

---

#### Config Object

The config argument is used to refine the results. Right now, the only option the API provides is for selecting which fields to return.

- `fields` An array that whitelists which fields will be returned. I would very much advise you use this to only return the data you need.

You can find the full list of available feeds [here](http://www.giantbomb.com/api/documentation#toc-0-14).

---

#### Examples

##### Returning only the name and wiki URL for a game:

```js
var config = {
  fields: [ 'name', 'site_detail_url' ]
};

gb.game(16909, config, function(err, res, body) {
  console.log(body.results);
});
```

Outputs the following:

```js
{
  name: 'Mass Effect',
  site_detail_url: 'http://www.giantbomb.com/mass-effect/3030-16909/'
}
```