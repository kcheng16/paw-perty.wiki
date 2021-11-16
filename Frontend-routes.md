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
  * `ListingIndex`
      * `ListingIndexItem`
  * `Map`
* `/listings/:id`
  * `ListingsShow`
  * `ReservationForm`
  * `ReviewForm`
* `/listings/new`
  * `ListingForm`
* `/listings/:id/edit`
  * `ListingForm`