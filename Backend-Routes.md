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
* `POST /api/listings` - create a listing
* `PATCH /api/listings/:id` - edit a listing
* `DELETE /api/listings/:id` - remove a listing

### `reservations`
* `GET /api/reservations` - returns relevant reservations
* `POST /api/reservations` - creates a reservation
* `PATCH /api/reservations/:id` - edits a reservation
* `DELETE /api/reservations/:id` - removes a reservation

### `reviews`
* `GET /api/reviews` - returns all of a user's reviews
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - removes a review



