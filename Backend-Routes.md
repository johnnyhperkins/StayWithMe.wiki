# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` - returns the user id and name
+ `POST /api/users` - creates a new user model
+ `PATCH /api/users/:id` - edits user model

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `listings`
+ `GET /api/listings` - returns listings filtered by query params (e.g. location, price, dates, etc)
+ `GET /api/listings/:id` - returns individual listing
+ `POST /api/listings` - creates a listing
+ `PATCH /api/listings/:id` - edit a listing
+ `DELETE /api/listings/:id` - remove a listing
+ `GET /api/users/:user_id/listings` - returns all listings for an individual user

### `bookings`
+ `POST /api/bookings` - create a booking
+ `PATCH /api/bookings/:id` - updates a booking
+ `PATCH /api/bookings/:id/approved` - updates to approved status for a booking
+ `PATCH /api/bookings/:id/denied` - updates to denied status for a booking
+ `PATCH /api/bookings/:id/pending` - updates to pending status for a booking
+ `DELETE /api/bookings/:id` - deletes a booking
+ `GET /api/listings/:listing_id/bookings/` - returns all bookings for a listing
+ `GET /api/users/:user_id/bookings/` - returns all bookings for a user

### `reviews`
+ `POST /api/reviews` - create a review
+ `PATCH /api/reviews/:id` - edit a review
+ `GET /api/users/:user_id/reviews/` - returns all reviews for an individual user
+ `GET /api/listings/:listing_id/reviews/` - returns all reviews for a listing

+ Don't think users or hosts should be able to delete reviews so I've left this off

### `listing_availabilities`
+ `POST /api/listing_availabilities` - create a listing availability
+ `DELETE /api/listing_availabilities/:id` - delete a listing availability
+ `PATCH /api/listing_availabilities/:id` - edit a listing availability
+ `GET /api/listings/:listing_id/listing_availabilities/` - returns all listing availabilities for a listing