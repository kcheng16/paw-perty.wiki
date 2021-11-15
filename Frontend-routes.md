# Frontend Routes

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

***

* `/users/:userId`
  * `ProfileComponent`
  * `ReservationIndex`
* `/user/:userId/reservations`
  * `ReservationIndex`
    * `ReservationIndexItem`
  * `ReservationForm`

***

* `/listings`
  * `ListingIndex`
  * `Map`
* `/listings/:id`
  * `ReservationIndex`
  * `ReservationForm`
  * `ReviewForm`
* `/listings/:id/edit`
  * `EditListingForm`