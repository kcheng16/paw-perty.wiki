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
    * `ReservationIndexItem`
  * `ListingIndex`
      * `ListingIndexItem`

***

* `/listings`
  * `ListingsIndex`
    * `ListingsIndexItem`
  * `Map`
* `/listings/:id`
  * `ListingsShow`
  * `ReservationForm`
  * `ReviewForm`
* `/listings/new`
  * `ListingForm`
* `/listings/:id/edit`
  * `ListingForm`