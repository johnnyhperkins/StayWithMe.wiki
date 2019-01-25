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
+ `/users/:id/`
  + `Profile`
  + `Bookings`
+ `/users/:id/edit`
  + `ProfileEditForm`
+ `/users/:id/reviews`
  + `UserReviews`
+ `/users/:id/inbox` //bonus
  + `MessagesIndex`
    + `MessagesIndexItem`