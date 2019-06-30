# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
_______________
_______________

## `users`
* `POST /api/users` - `sign up`
* `GET /api/users/:user_id` - `user profile`

## `session`
* `POST /api/session` - `log in`
* `DELETE /api/session` - `log out`

## `spots`
* `GET /api/spots` - `fetch all spots`
* `GET /api/spots/:spot_id` - `fetch a spot` 
* `POST /api/spots` - `create a spot`
* `PATCH /api/spots/:spot_id` - `update a spot`
* `DELETE /api/spots/:spot_id` - `delete a spot`

## `locations`
* `GET /api/locations` - `fetch all locations`
* GET /api/locations/:location_id - `fetch all spots for that location`

## `bookings`
* `GET /api/bookings` - `fetch all bookings for current_user or spot`
* `POST /api/spots/:spot_id/bookings` - `create a new booking`
* `PATCH /api/bookings/:bookings_id` - `update a booking`
* `DELETE /api/bookings/:bookings_id` - `delete a booking`

## `reviews`
* `GET /api/reviews` - `fetch all review for a spot`
* `POST /api/spots/:spot_id/reviews` - `create a new review`
* `PATCH /api/reviews/:review_id` - `update a review`
* `DELETE /api/reviews/:review_id` - `delete a review`