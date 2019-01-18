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

### `bookings`
+ `GET /api/bookings/:listing_id/` - returns all bookings for a listing
+ `POST /api/bookings` - create a booking
+ `PATCH /api/bookings/:id/` - updates a booking
+ `DELETE /api/bookings/:id` - deletes a listing

### `reviews`
+ `GET /api/reviews/:listing_id/` - returns all reviews for a listing
+ `POST /api/reviews` - create a review

+ Don't think users or hosts should be able to delete reviews so I've left this off

### `listing_availabilities`
+ `POST /api/listing_availabilities` - create a listing availability
+ `DELETE /api/listing_availabilities/:id` - delete a listing availability
+ `PATCH /api/listing_availabilities/:id` - edit a listing availability
+ `GET /api/listing_availabilities/:listing_id` - returns all listing availabilities for a listing