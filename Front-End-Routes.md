## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + `NavBar`
    + (main component goes here)
    + `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SignUpForm`
+ `/search`
  + `ListingsMap`
  + `ListingsResultsIndex`
    + `ListingsResultsIndexItem`
+ `/listings/:id`
  + `Listing`
    + `FloatingBookingForm`
    + `Reviews`
+ `/listings/new`
  + `CreateListingFormContainer`
    + `ListingForm`
+ `/listings/:id/edit`
  + `EditListingFormContainer`
    + `ListingForm`
+ `/users/:user_id/`
  + `Profile`
  + `Bookings`
+ `/users/:user_id/edit`
  + `ProfileEditForm`
+ `/users/:user_id/inbox` //bonus
  + `MessagesIndex`
    + `MessagesIndexItem`