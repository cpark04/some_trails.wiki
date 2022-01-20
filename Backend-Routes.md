# Backend Routes
## HTML
* `GET /` - `StaticPagesController#root`

## API EndPoints
### `users`
* `GET /api/users/:user_id` - returns user's favorited trails and reviews
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `parks`
* `GET /api/parks` - returns a list of parks
* `GET /api/parks/:park_id` - shows one specific park of a `:id`

### `trails`
* `GET /api/trails` - returns a list of trails
* `GET /api/trails/:trail_id` - shows one specific trail of a `:id`

### `reviews`
* `POST /api/trails/:id/reviews` - creates a new review for a specific trail
* `PATCH /api/trails/:trail_id/reviews/:review_id` - edits a review for a specific trail
* `DELETE /api/trails/:trail_id/reviews/:review_id` - deletes a review for a specific trail
