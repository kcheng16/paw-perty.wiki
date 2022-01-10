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
* `/users/:userId/reservations`
  * `ReservationIndex`
    * `ReservationIndexItem`
* `/users/:userId/listings`
  * `ListingIndex`
      * `ListingIndexItem`

***

* `/listings`
  * `ListingsIndex`
    * `ListingsIndexItem`
* `/listings/:id`
  * `ListingsShow`
  * `ReservationForm`
  * `ReviewForm`
* `/listings/new`
  * `ListingForm`
* `/listings/:id/edit`
  * `ListingForm`

***

* `/search/:city`
  * `ListingsIndex`
    * `ListingsIndexItem`
  * `Map`