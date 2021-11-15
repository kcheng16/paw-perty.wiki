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
* `GET /api/listings` - returns relevant listings (filtered by data/params)
* `GET /api/listings/:id` - returns a listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:id` - edits a listing
* `DELETE /api/listings/:id` - removes a listing

### `bookings`
* `GET /api/bookings` - returns relevant bookings
* `GET /api/bookings/:id` - returns a booking
* `POST /api/bookings` - creates a booking
* `PATCH /api/bookings/:id` - edits a booking
* `DELETE /api/bookings/:id` - removes a booking

### `reviews`
* `GET /api/reviews` - returns relevant reviews
* `GET /api/reviews/:id` - returns a review
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - removes a review



