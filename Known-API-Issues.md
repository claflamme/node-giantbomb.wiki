The issues listed here are outside the scope of this package and must be addressed by the developers at Giant Bomb/CBS Interactive. Not all items listed are bugs - some items document missing functionality, and some are working as intended but behave unusually nonetheless.

If you know of any problems not listed here, please open an issue or, better yet, make a post in the [Giant Bomb API Developers forum](http://www.giantbomb.com/forums/api-developers-3017/).

## search

- Searching multiple resources at once returns an incorrect number of results per page. [[post](http://www.giantbomb.com/forums/api-developers-3017/search-endpoint-returning-wrong-number-of-results-1790194/#3)]

## platforms

- Sorting by the `install_base` field does not work correctly. The numbers are sorted "alphabetically" i.e. all numbers starting with 1 come first, then all with 2, etc (1, 100, 11, 2, 20, 3). [[post](http://www.giantbomb.com/forums/api-developers-3017/platforms-endpoint-sorting-incorrectly-by-install--1791497/#1)]

## reviews

- Review objects do not have an `id` field when returned from the **/reviews** endpoint.
- You can't perform a useful search on reviews since the `deck` and `description` fields are not filterable (understandable, as it's difficult data to index efficiently).
- Filtering reviews by a game (i.e. "show me reviews for game X") causes a 500 error. [[post](http://www.giantbomb.com/forums/api-developers-3017/filtering-reviews-by-game-returns-500-error-1791576)]

## user_reviews

- User review objects do not have an `id` field when returned from the **/user_reviews** endpoint.
- Also not searchable, since `deck` and `description` are not filterable.
- Filtering user reviews by a specific game doesn't work. The results still contain all user reviews for all games.

## game_ratings

- Getting ratings from more than one rating board doesn't work. Getting them from one or all rating boards works, though.

## genres

- The **/genres** endpoint doesn't allow any filtering or sorting, not even by name.
