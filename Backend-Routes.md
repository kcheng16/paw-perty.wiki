# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed listing and for the User Search feature
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `listings`
* `GET /api/listings` - returns all relevant listings (filtered by data/params)
* `GET /api/listings/:id` - returns a single listing
* `GET /api/users/:user_id/listings` - returns all of user's listings
* `GET /api/users/:user_id/listings/:id` - returns a single user's listing
* `POST /api/users/:user_id/listings` - user can create a listing
* `PATCH /api/users/:user_id/listings/:id` - user can edit a listing
* `DELETE /api/users/:user_id/listings/:id` - user can remove a listing

### `reservations`
* `GET /api/users/:user_id/reservations` - returns relevant reservations
* `POST /api/users/:user_id/reservations` - creates a reservation
* `PATCH /api/users/:user_id/reservations/:id` - edits a reservation
* `DELETE /api/users/:user_id/reservations/:id` - removes a reservation

### `reviews`
* `GET /api/users/:user_id/reviews` - returns all of a user's reviews
* `POST /api/users/:user_id/reviews` - creates a review
* `PATCH /api/users/:user_id/reviews/:id` - edits a review
* `DELETE /api/users/:user_id/reviews/:id` - removes a review



