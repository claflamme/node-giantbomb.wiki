The issues listed here are outside the scope of this package and must be addressed by the developers at Giant Bomb/CBS Interactive. Not all items listed are bugs - some items document missing functionality, and some are working as intended but behave unusually nonetheless.

If you know of any problems not listed here, please open an issue or, better yet, make a post in the [Giant Bomb API Developers forum](http://www.giantbomb.com/forums/api-developers-3017/).

## platforms

- Sorting by the `install_base` field does not work correctly. The numbers are sorted "alphabetically" i.e. all numbers starting with 1 come first, then all with 2, etc (1, 100, 11, 2, 20, 3). [[post](http://www.giantbomb.com/forums/api-developers-3017/platforms-endpoint-sorting-incorrectly-by-install--1791497/#1)]

## reviews

- Review objects do not have an ID field when returned from the `/reviews` endpoint.
- You can't perform a useful search on reviews since the `deck` and `description` fields are not filterable.
