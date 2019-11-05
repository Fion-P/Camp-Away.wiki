# HTML 
* `Get /` `StaticPagesController#root`

# API Endpoints
## `users`
* `POST /api/users` - user sign up 
* `GET /api/users/:id` - user show page
  *  Connects with booking table to allow users to show, create, update, and delete bookings

## `session`
* `POST /api/session` - user login
* `GET /api/session` - user logout

## `camps`
* `GET /api/camps` - camps index
* `GET /api/camps/:id` - camp show page
  * Renders review form
  * Renders review index

## `bookings` 
* `GET /api/bookings` - bookings index
* `POST /api/bookings` - create a booking
* `PATCH /api/camps/:id` - edit a booking
* `DELETE /api/camps/:id` - cancel a booking

## `reviews`
* `POST /api/reviews` - create a review
* `PATCH /api/users/:user_id/reviews/:id` - lets a user edit their review
* `DELETE /api/users/:user_id/reviews/:id` - lets a user delete their review