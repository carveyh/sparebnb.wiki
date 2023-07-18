# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontEndIndex`

## API Endpoints

### `users`
+ `GET /api/users` - returns detailed information for all users
+ `POST /api/users` - signs up a new user

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - sign in
+ `DELETE /api/session` - sign out

### `listings`
+ `GET /api/listings` - returns relevant listings (filtered by `data`/`params`)
+ `GET /api/listings/:id` - returns a single specific listing
+ `POST /api/listings/` - creates a new listing
+ `PATCH /api/listings/:id` - edits an existing listing
+ `DELETE /api/listings/:id` - removes a listing

<!-- ------------------------------------ -->
<!-- BELOW SECTIONS: NEED FURTHER REVIEW: -->
<!-- ------------------------------------ -->

<!-- How would you filter for reservations based on listing, or host, or reserver? -->
<!-- And so do I need to nest these routes under any others? -->
### `reservations`
+ `GET /api/reservations` - returns relevant reservations
+ `GET /api/reservations/:id` - returns a single specific reservation
+ `POST /api/reservations` - creates a new reservation
+ `PATCH /api/reservations/:id` - edits an existing reservation whose end_date has not yet occurred
+ `DELETE /api/reservations/:id` - removes a reservation whose start_date is not yet passed

### `reservation_reviews`
+ `GET /api/reservation_reviews` - returns relevant reservation reviews
+ `GET /api/reservation_reviews/:id` - returns a single specific reservation review
<!-- Isolated just this backend route to be nested, since can only create a review given a reservation. Is this correct...? -->
+ `POST /api/reservations/:id/reservation_reviews` - creates a new reservation review associated with a reservation if 2 weeks has not passed since reservation's end_date
+ `PATCH /api/reservation_reviews/:id` - edits an existing reservation review if 2 weeks has not passed since reservation's end_date
+ `DELETE /api/reservation_reviews/:id` - removes an existing reservation review

### `guest_reviews`
+ `GET /api/guest_reviews` - returns relevant guest reviews
+ `GET /api/guest_reviews/:id` - returns a single specific guest review
<!-- Isolated just this backend route to be nested, since can only create a review given a reservation. Is this correct...? -->
+ `POST /api/reservations/:id/guest_reviews` - creates a new guest review associated with a reservation if 2 weeks has not passed since reservation's end_date
+ `PATCH /api/guest_reviews/:id` - edits an existing guest review if 2 weeks has not passed since reservation's end_date
+ `DELETE /api/guest_reviews/:id` - removes an existing guest review




