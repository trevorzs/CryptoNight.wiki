# Backend Routes
## HTML
+ `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
+ `GET /api/users` - returns the dashboard and user watchlist
+ `POST /api/users` - account creation

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `stocks`
+ `GET /api/stocks` - returns a list of all stocks/companies in database
+ `GET /api/stocks/:id` - returns single stock/company
+ `POST /api/stocks` - add new stock/company

### `watchlist`
+ `POST /api/watchlist/stocks` - adds a stock to watchlist
+ `DELETE /api/watchlist/stocks/:id` - remove stock from watchlist

