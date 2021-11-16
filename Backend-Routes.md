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
* `GET /api/listings/:query` - returns relevant listings (filtered by data/params)
* `GET /api/listings` - returns all listing
* `GET /api/listings/:id` - returns a listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:id` - edits a listing
* `DELETE /api/listings/:id` - removes a listing

### `reservations`
* `GET /api/reservations` - returns relevant reservations
* `GET /api/reservations/:id` - returns a reservation
* `POST /api/reservations` - creates a reservation
* `PATCH /api/reservations/:id` - edits a reservation
* `DELETE /api/reservations/:id` - removes a reservation

### `reviews`
* `GET /api/reviews` - returns relevant reviews
* `GET /api/reviews/:id` - returns a review
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - removes a review



