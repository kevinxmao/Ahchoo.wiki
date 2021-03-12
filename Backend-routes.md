# Backend Routes

## HTML
  * `GET /` `StaticPagesController#Root`
## API Endpoints
### `users`
  * `GET /api/users/:id` - returns user's information and portfolio on dashboard
  * `POST /api/users` - user sign up
  * `PATCH /api/users/:id` - edit user information
### `session`
  * `POST /api/session` - sign in
  * `DELETE /api/session` - sign out
### `securities`
  * `GET /api/securities/:id` - returns security information
  * `POST /api/securities` - add securities to database
### `watchlist`
  * `GET /api/watchlists/:id` - returns a watchlist
  * `POST /api/watchlists` - make a new watchlist
  * `PATCH /api/watchlists/:id` - edit watchlist
  * `DELERE /api/watchlists/:id` - delete a watchlist
### `holdings`
  * `GET /api/holdings` - returns a user's holdings
  * `GET /api/holdings/:id` - returns on one holding in portfolio
  * `POST /api/holdings` - purchase new shares
  * `PATCH /api/holdings/:id` - modify shares owned of a security
  * `DELETE /api/holdings/:id` - sell all shares

